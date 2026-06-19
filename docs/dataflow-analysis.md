# 数据流追踪与派生计算优化分析

> 分析范围：Dashboard、AnalysisWorkbench、VariantComparison 三个页面
> 分析维度：用户交互 → 状态变更 → UI 重渲染完整路径、组件内派生数据、重复计算识别、API fallback 接入点

---

## 一、全局状态架构

应用使用 **Zustand**（[useAnalysisStore.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts)）作为唯一全局状态容器，包含：

| 状态域 | 类型 | 说明 |
|--------|------|------|
| `projects` / `batches` / `samples` | 基础实体数组 | 项目、批次、样本的全量数据 |
| `analyses` / `variants` / `reports` | 业务实体数组 | 分析任务、变异位点、报告 |
| `alignmentResults` | 比对结果数组 | 序列比对输出 |
| `selectedSampleIds` / `selectedVariantIds` | 选择集 | 当前选中的样本/变异ID |
| `currentProject` / `currentBatch` / `currentAnalysis` | 当前实体 | 正在操作的实体引用 |
| `filters` | 过滤条件 | 全局过滤状态 |
| `loading` / `error` | UI状态 | 加载和错误标志 |

**关键问题**：Zustand store 使用 `create()` 不带 selector，所有消费组件在 **任意状态字段变化时都会重新渲染**（因为直接解构整个 store）。

---

## 二、Dashboard 页面数据流

源文件：[Dashboard.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx)

### 2.1 数据流图

```
┌─────────────────────────────────────────────────────────┐
│                    用户交互层                            │
│  ┌──────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │ 点击卡片  │  │ 点击新建分析  │  │ 点击最近分析链接  │   │
│  └────┬─────┘  └──────┬───────┘  └────────┬─────────┘   │
│       │               │                    │             │
│       ▼               ▼                    ▼             │
│  Link导航       navigate('/workbench')   Link导航        │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                    状态层                                │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Zustand Store: projects, analyses, samples,    │    │
│  │  variants (全量订阅，任何变化触发重渲染)          │    │
│  └──────────────────────┬──────────────────────────┘    │
│                         │                               │
│  ┌──────────────────────▼──────────────────────────┐    │
│  │  Local State: stats(API结果), loading           │    │
│  └──────────────────────┬──────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│              组件内派生数据（每次渲染重算）                │
│                                                         │
│  1. statCards[] ← stats 映射为卡片配置数组               │
│  2. recentAnalyses ← analyses.slice(0, 5)               │
│  3. activeProjects ← projects.filter(active).slice(0,4) │
│  4. 变异分布百分比 ← snp/indel/pathogenic / total * 100 │
│  5. 项目进度条宽度 ← Math.random() * 50 + 30  ⚠️ BUG   │
└─────────────────────────────────────────────────────────┘
                          │
┌─────────────────────────────────────────────────────────┐
│                    UI 渲染层                             │
│  统计卡片 | 运行中提示 | 最近分析列表 | 进行中项目 |     │
│  变异类型分布 | 快速操作区                               │
└─────────────────────────────────────────────────────────┘
```

### 2.2 用户交互 → 状态变更 → 重渲染路径

| 用户操作 | 状态变更 | 重渲染范围 |
|---------|---------|-----------|
| 页面加载 | `useEffect` 触发 → fetch `/api/stats/overview` → `setStats(data)` → `setLoading(false)` | 全页面（loading → 内容） |
| API 请求失败 | catch 分支 → `setStats(fallbackStats)` → `setLoading(false)` | 全页面（使用 fallback 数据） |
| 点击"新建分析"按钮 | `navigate('/workbench')`（路由跳转，无本地状态变更） | 无重渲染（卸载） |
| 点击统计卡片 | `<Link>` 路由跳转 | 无重渲染（卸载） |
| store 中任意字段变化 | Zustand 通知订阅者 | **整页重渲染**（即使数据与 Dashboard 无关） |

### 2.3 组件内派生数据清单

| # | 派生数据 | 计算位置 | 计算方式 | 重算频率 | 问题 |
|---|---------|---------|---------|---------|------|
| D1 | `statCards` | [L42-79](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L42-L79) | `stats` → 数组映射，每次渲染生成新数组 | 每次渲染 | 无 `useMemo`，新数组引用导致子组件不必要重渲染 |
| D2 | `recentAnalyses` | [L81](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L81) | `analyses.slice(0, 5)` | 每次渲染 | store 任意变化重算；slice 创建新数组 |
| D3 | `activeProjects` | [L82](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L82) | `projects.filter(p => p.status === 'active').slice(0,4)` | 每次渲染 | filter + slice 每次渲染执行 |
| D4 | 变异分布百分比 | [L235](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L235), [L245](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L245), [L255](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L255) | `type / total * 100` | 每次渲染 | 在 JSX 内联计算 |
| D5 | 项目进度条宽度 | [L212](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L212) | `Math.min(95, 30 + Math.random() * 50)` | **每次渲染** | ⚠️ **严重BUG**：使用 `Math.random()` 导致每次重渲染进度条宽度随机跳动，非确定性渲染 |

### 2.4 API Fallback 接入点

| API 端点 | 调用位置 | Fallback 触发条件 | Fallback 数据来源 |
|----------|---------|-----------------|-----------------|
| `GET /api/stats/overview` | [L23](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L23) | fetch 抛异常（网络错误/服务未启动） | 硬编码默认值 + store 中 `samples.length`/`analyses.length`/`variants.length` |

**Fallback 缺陷**：
- `samples.byProject` 始终为空数组 `[]`
- 分析状态统计（completed/running/pending/failed）使用硬编码数字 `{completed:3, running:1, pending:1, failed:0}`，不从 store 数据计算
- 变异统计（pathogenic/snp/indel）使用硬编码数字 `{pathogenic:12, snp:60, indel:20}`
- 项目统计使用硬编码 `{total:4, active:3, completed:1}`

---

## 三、AnalysisWorkbench 页面数据流

源文件：[AnalysisWorkbench.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx)

### 3.1 数据流图

```
┌──────────────────────────────────────────────────────────────┐
│                       用户交互层                              │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────┐  │
│  │填写名称│ │选择项目│ │选择批次│ │勾选样本│ │添加/配置  │  │
│  │/描述   │ │/批次   │ │        │ │        │ │步骤/参数  │  │
│  └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘ └────┬─────┘  │
│      │          │          │          │           │         │
│      ▼          ▼          ▼          ▼           ▼         │
│  setAnalysis* setSelected* setSelected* setSelected* addStep/│
│  Name/Desc    ProjectId  BatchId   SampleIds  updateStep... │
│                                                              │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐                │
│  │运行分析│ │保存模板│ │ 重置   │ │删除步骤│                │
│  └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘                │
│      │          │          │          │                      │
│      ▼          ▼          ▼          ▼                      │
│  runAnalysis() saveAs     resetForm() removeStep()          │
│  → createAnalysis Template()                               │
│  → runAlignment       → localStorage                        │
│  → completeAnalysis    或store action                       │
└──────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────────────────────────────────────┐
│                        状态层                                │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Local State: analysisName, analysisDescription,       │  │
│  │  selectedProjectId, selectedBatchId, steps[],          │  │
│  │  selectedStepId, editorMode, selectedTool,             │  │
│  │  showVersionHistory                                    │  │
│  └──────────────────────────┬─────────────────────────────┘  │
│                             │                                │
│  ┌──────────────────────────▼─────────────────────────────┐  │
│  │  Zustand Store (全量订阅):                              │  │
│  │  samples, projects, batches, analyses,                  │  │
│  │  alignmentResults, selectedSampleIds, currentAnalysis,  │  │
│  │  loading, error + 所有actions                           │  │
│  └──────────────────────────┬─────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────────────────────────────────────┐
│             组件内派生数据（每次渲染重算）                     │
│                                                              │
│  1. availableSamples ← 按batchId/projectId过滤samples       │
│  2. selectedStep ← steps.find(s => s.id === selectedStepId) │
│  3. selectedToolConfig ← ALIGNMENT_TOOLS.find(...)          │
│  4. filteredBatches ← 按projectId过滤batches                │
│  5. steps渲染中: ALIGNMENT_TOOLS.find() 每个步骤调用一次     │
│  6. 命令行预览字符串 ← Object.entries(parameters).map(...)   │
│  7. 分析进度百分比 ← currentStep / steps.length * 100       │
│  8. sample选中判断: selectedSampleIds.includes() 每样本调用  │
└──────────────────────────────────────────────────────────────┘
                               │
┌──────────────────────────────────────────────────────────────┐
│                       UI 渲染层                              │
│  基本信息表单 | 分析步骤列表 | 样本选择 | 工具选择面板 |      │
│  参数配置面板 | 结果预览 | 当前分析状态条                    │
└──────────────────────────────────────────────────────────────┘
```

### 3.2 用户交互 → 状态变更 → 重渲染路径

| 用户操作 | 状态变更链路 | 重渲染范围 |
|---------|------------|-----------|
| 输入分析名称 | `onChange` → `setAnalysisName(e.target.value)` → local state 更新 | 整页重渲染（但只有名称输入框相关DOM实际变化） |
| 选择项目 | `onChange` → `setSelectedProjectId(value)` + `setSelectedBatchId('')` | 整页重渲染（availableSamples/filteredBatches 重算，样本列表刷新） |
| 选择批次 | `onChange` → `setSelectedBatchId(value)` | 整页重渲染（availableSamples 重算） |
| 勾选样本 checkbox | `onChange` → `setSelectedSampleIds([...ids, newId])` → **Zustand store 更新** | ⚠️ **所有订阅store的组件重渲染**（不仅是当前页面） |
| 点击添加步骤(+) | `addStep(toolId)` → `setSteps([...steps, newStep])` + `setSelectedStepId()` + `setSelectedTool()` + `setEditorMode()` | 整页重渲染（步骤列表增加，切换到配置面板） |
| 修改参数值 | `updateStepParameter()` → `setSteps(steps.map(...))` | 整页重渲染（参数值更新，命令行预览重算） |
| 删除步骤 | `removeStep(stepId)` → `setSteps(steps.filter(...))` + 可能重置 editorMode | 整页重渲染 |
| 点击"运行分析" | `runAnalysis()` → `createAnalysis()` → store更新 → `runAlignment()` → store更新 → `completeAnalysis()` → store更新 | **多轮全页+全局重渲染**（每次store set触发） |
| 点击"保存模板" | `saveAsTemplate()` → store `saveAnalysisTemplate()` 或直接写 localStorage | store更新触发全局重渲染 |
| 点击"重置" | `resetForm()` → 批量 set* 重置所有local state + store `setCurrentAnalysis(null)` + `setSelectedSampleIds([])` | 全页重渲染 |
| 点击步骤项 | `onClick` → `setSelectedStepId()` + `setEditorMode('configure')` | 全页重渲染（切换到配置面板） |

### 3.3 组件内派生数据清单

| # | 派生数据 | 计算位置 | 计算方式 | 重算频率 | 问题 |
|---|---------|---------|---------|---------|------|
| W1 | `availableSamples` | [L33-37](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L33-L37) | 三层条件过滤 `samples.filter()` | 每次渲染 | 与 VariantComparison 的 `availableSamples` **完全相同逻辑**，无 memo |
| W2 | `selectedStep` | [L39](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L39) | `steps.find(s => s.id === selectedStepId)` | 每次渲染 | O(n) find 每次执行 |
| W3 | `selectedToolConfig` | [L40](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L40) | `ALIGNMENT_TOOLS.find(t => t.id === selectedStep.toolId)` | 每次渲染 | 与 W2 链式调用，render 循环中对 ALIGNMENT_TOOLS 做 find |
| W4 | `filteredBatches` | [L172-174](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L172-L174) | `batches.filter(b => b.projectId === selectedProjectId)` | 每次渲染 | 与 VariantComparison 的 `filteredBatches` **完全相同逻辑** |
| W5 | 步骤项 tool 查询 | [L299](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L299) | `ALIGNMENT_TOOLS.find(t => t.id === step.toolId)` 在 map 循环内 | 每次渲染 × 步骤数 | 每个步骤项都做一次 O(8) find，**重复查询同一toolId** |
| W6 | 命令行预览字符串 | [L470-472](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L470-L472) | `Object.entries().map().filter().join(' ')` | 每次渲染（configure模式下） | 参数字符串拼接每次重算 |
| W7 | 进度百分比 | [L527](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L527) | `(currentStep / steps.length) * 100` | 每次渲染（有currentAnalysis时） | JSX 内联计算 |
| W8 | 样本选中判断 | [L346](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L346), [L353](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L353) | `selectedSampleIds.includes(sample.id)` 在 map 循环内 | 每次渲染 × 可见样本数 | ⚠️ O(n×m) 复杂度；checkbox 的 `checked` 和 `className` 两处重复调用 `includes()` |
| W9 | runAnalysis 内的 tool 查询 | [L93-95](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L93-L95) | `ALIGNMENT_TOOLS.find()` 在 steps.map 内 | 仅点击"运行"时 | 事件处理器内，不影响渲染性能，但代码重复 |

### 3.4 API Fallback 接入点

AnalysisWorkbench 页面组件本身 **没有直接的 fetch 调用**。所有数据操作通过 Zustand store actions 进行，而 store actions 当前全部基于 mock 数据：

| Store Action | API 对应端点 | 当前实现 | Fallback 接入位置 |
|-------------|-------------|---------|-----------------|
| `createAnalysis` | `POST /api/analyses` | [useAnalysisStore.ts#L253-292](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L253-L292)：`delay(400)` 后直接构造对象插入数组 | 将 `delay(400)` 替换为 `fetch('/api/analyses', {method:'POST'})`，catch 回退到当前mock逻辑 |
| `runAlignment` | `POST /api/align` | [useAnalysisStore.ts#L174-187](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L174-L187)：`delay(1500)` 后调用 `generateAlignmentResult()` | 替换为 `fetch('/api/align', {method:'POST', body:...})`，catch 回退到 mock 生成 |
| `completeAnalysis` | `PUT /api/analyses/:id` | [useAnalysisStore.ts#L189-251](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L189-L251)：本地更新状态机 + 自动生成报告 | 替换为 fetch PUT 请求，catch 回退到本地状态更新 |
| `saveAnalysisTemplate` | （无对应API） | [useAnalysisStore.ts#L565-583](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L565-L583)：localStorage | 可扩展为 API 持久化 |

---

## 四、VariantComparison 页面数据流

源文件：[VariantComparison.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx)

### 4.1 数据流图

```
┌────────────────────────────────────────────────────────────────┐
│                         用户交互层                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐  │
│  │选择项目/ │ │勾选样本  │ │搜索/筛选 │ │点击行查看详情    │  │
│  │批次      │ │(≥2个)    │ │条件变更  │ │/导出             │  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────────┬─────────┘  │
│       │             │            │                 │            │
│       ▼             ▼            ▼                 ▼            │
│  setSelected*  setSelected*  setSearchText/  setSelectedVariant/│
│  ProjectId/    SampleIds     setFilter*/     handleExport*()   │
│  BatchId                    setShow*Only                       │
│                  │                                             │
│                  ▼                                             │
│          ┌──────────────────┐                                   │
│          │ useEffect 触发   │                                   │
│          │ fetch /api/      │                                   │
│          │ variants/compare │                                   │
│          └────────┬─────────┘                                   │
└────────────────────────────────────────────────────────────────┘
                            │
┌────────────────────────────────────────────────────────────────┐
│                         状态层                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Local State: selectedProjectId, selectedBatchId,        │  │
│  │  searchText, filterType, filterEffect, filterClinical,   │  │
│  │  showSharedOnly, showUniqueOnly, selectedVariant,        │  │
│  │  showFilters, comparisonResults, loading                 │  │
│  └──────────────────────────┬───────────────────────────────┘  │
│                             │                                  │
│  ┌──────────────────────────▼───────────────────────────────┐  │
│  │  Zustand Store (全量订阅):                                │  │
│  │  samples, variants, selectedSampleIds, projects, batches │  │
│  └──────────────────────────┬───────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                            │
┌────────────────────────────────────────────────────────────────┐
│              组件内派生数据（每次渲染重算）                      │
│                                                                │
│  1. availableSamples ← 按batch/project过滤samples (与WB重复)  │
│  2. filteredBatches ← 按project过滤batches (与WB重复)         │
│  3. filteredResults ← 多条件filter(搜索+类型+影响+临床+共有)  │
│  4. stats {total, shared, unique, pathogenic} ← 4次filter遍历 │
│  5. getSampleName() ← samples.find() (每样本线性搜索)         │
│  6. 每样本变异计数 ← variants.filter(v => v.sampleId === id)  │
│                                .length 在渲染循环内每样本调用   │
│  7. selectedSampleIds.includes() 在checkbox渲染中重复调用     │
└────────────────────────────────────────────────────────────────┘
                            │
┌────────────────────────────────────────────────────────────────┐
│                        UI 渲染层                               │
│  统计卡片 | 样本选择面板 | 已选样本列表 | 搜索筛选栏 |         │
│  变异比对表格 | 变异详情弹窗                                   │
└────────────────────────────────────────────────────────────────┘
```

### 4.2 用户交互 → 状态变更 → 重渲染路径

| 用户操作 | 状态变更链路 | 重渲染范围 |
|---------|------------|-----------|
| 选择项目 | `setSelectedProjectId()` + `setSelectedBatchId('')` + `setSelectedSampleIds([])` | 全页重渲染，样本列表刷新 |
| 选择批次 | `setSelectedBatchId()` + `setSelectedSampleIds([])` | 全页重渲染，样本列表刷新 |
| 勾选/取消样本 | `setSelectedSampleIds([...ids, id])` → **Zustand store 更新** → `useEffect` 因依赖变化触发 → fetch API → `setComparisonResults()` | **两轮全页重渲染**：①store更新立即重渲染 ②API返回后二次重渲染 |
| 输入搜索文字 | `setSearchText(e.target.value)` | 全页重渲染（filteredResults 重算） |
| 切换筛选条件 | `setFilterType/Effect/Clinical()` | 全页重渲染（filteredResults 重算） |
| 勾选"仅共有/仅特有" | `setShowSharedOnly/UniqueOnly()` (互斥切换) | 全页重渲染 |
| 点击表格行 | `setSelectedVariant(result.variant)` | 全页重渲染 + 弹窗出现 |
| 关闭弹窗 | `setSelectedVariant(null)` | 全页重渲染 + 弹窗消失 |
| 点击"导出结果" | `handleExportResults()` → DOM操作创建a标签下载CSV | 无状态变更，不触发重渲染 |
| 点击"导出详情" | `handleExportVariantDetail(variant)` → Blob下载JSON | 无状态变更，不触发重渲染 |
| API 请求失败 | catch 分支在客户端做 variantMap 分组计算 → `setComparisonResults(results)` | 全页重渲染（使用客户端计算结果） |

### 4.3 组件内派生数据清单

| # | 派生数据 | 计算位置 | 计算方式 | 重算频率 | 问题 |
|---|---------|---------|---------|---------|------|
| V1 | `availableSamples` | [L60-64](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L60-L64) | 三层条件 filter | 每次渲染 | **与 W1 完全相同代码**，跨页面重复 |
| V2 | `filteredBatches` | [L66-68](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L66-L68) | `batches.filter(b => b.projectId === ...)` | 每次渲染 | **与 W4 完全相同代码**，跨页面重复 |
| V3 | `filteredResults` | [L119-136](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L119-L136) | 多条件链式 `.filter()`：搜索文本 + type + effect + clinical + sharedOnly + uniqueOnly | 每次渲染 | O(n) 遍历全部 comparisonResults；搜索字段做4次 `.toLowerCase().includes()` |
| V4 | `stats` 对象 | [L140-145](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L140-L145) | 4次独立 `.filter()` 遍历 comparisonResults | 每次渲染 | ⚠️ **同一数组遍历4遍**计算4个统计值，应为单次 reduce |
| V5 | `getSampleName` 函数 | [L138](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L138) | `samples.find(s => s.id === sampleId)?.name` | 每次渲染创建新函数引用；调用时O(n)线性搜索 | 在"已选样本"列表中对每个id调用一次find；可预先构建 `Map<id, name>` |
| V6 | 每样本变异计数 | [L282](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L282) | `variants.filter(v => v.sampleId === sample.id).length` 在样本列表map内 | 每次渲染 × 可见样本数 | ⚠️ O(n×m) 复杂度；对同一sampleId重复filter；应为预计算的 Map 或 count 记录 |
| V7 | sample选中判断 | [L263](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L263), [L270](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L270) | `selectedSampleIds.includes(sample.id)` | 每次渲染 × 可见样本数 × 2处调用 | 与 W8 相同问题：checkbox checked 和 className 两处重复 includes |
| V8 | 导出CSV数据行 | [L153-166](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L153-L166) | `comparisonResults.map(r => [...])` | 仅点击导出时 | 事件处理器内，不影响渲染性能 |

### 4.4 API Fallback 接入点

| API 端点 | 调用位置 | Fallback 触发条件 | Fallback 数据来源 |
|----------|---------|-----------------|-----------------|
| `GET /api/variants/compare?sampleIds=...` | [L81](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L81) | fetch 抛异常 | **客户端完整重算**：遍历 `selectedSampleIds` → 从 store `variants` 中按 sampleId 过滤 → 用 `Map<chrom-pos-ref-alt, {variant, samples[]}>` 分组 → 生成 ComparisonResult[] |

**重要发现**：客户端 fallback 逻辑（[L87-110](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L87-L110)）与服务端 API 逻辑（[api/index.ts#L224-247](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/api/index.ts#L224-L247)）**完全相同**——同样使用 `variantMap`（Map），同样按 `${chromosome}-${position}-${ref}-${alt}` 建 key，同样计算 `isShared`/`isUnique`。这是典型的前后端逻辑重复。

---

## 五、跨页面重复计算汇总

### 5.1 跨页面完全相同的派生逻辑

| 逻辑 | Dashboard | AnalysisWorkbench | VariantComparison | 建议提取位置 |
|------|-----------|-------------------|-------------------|-------------|
| 按 projectId/batchId 过滤 samples | — | W1 [L33-37](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L33-L37) | V1 [L60-64](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L60-L64) | `src/utils/sampleFilters.ts` 或 store selector |
| 按 projectId 过滤 batches | — | W4 [L172-174](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L172-L174) | V2 [L66-68](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L66-L68) | `src/utils/batchFilters.ts` 或 store selector |
| `ALIGNMENT_TOOLS.find(t => t.id === toolId)` | — | W3, W5, W9（多处） | — | 已存在 `getToolConfig()` in [toolConfigs.ts#L122-124](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/shared/toolConfigs.ts#L122-L124)，但组件未使用 |
| `selectedSampleIds.includes()` 判断选中态 | — | W8（2处/样本） | V7（2处/样本） | 使用 `Set` 数据结构或 `useMemo` 构建查找表 |

### 5.2 前后端重复的业务逻辑

| 逻辑 | 前端位置 | 后端位置 | 问题 |
|------|---------|---------|------|
| 变异比对分组（Map by chrom-pos-ref-alt） | VariantComparison fallback [L87-110](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L87-L110) | API `/api/variants/compare` [api/index.ts#L224-247](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/api/index.ts#L224-L247) | 同一算法写两遍，维护成本×2 |
| 统计概览数据计算 | Dashboard fallback [L29-34](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L29-L34) | API `/api/stats/overview` [api/index.ts#L428-456](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/api/index.ts#L428-L456) | fallback 使用硬编码数字，未真正重算 |
| 序列比对结果生成 | store `runAlignment` [L174-187](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L174-L187) | API `/api/align` [api/index.ts#L273-289](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/api/index.ts#L273-L289) | 都调用 `generateAlignmentResult()` |
| 报告生成逻辑 | store `generateReport` [L336-446](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L336-L446) | API `POST /api/reports` [api/index.ts#L309-425](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/api/index.ts#L309-L425) | variantSummary/sampleTableData/variantTypeData 计算完全重复 |

### 5.3 Store 内部重复计算

| 位置 | 重复计算 | 说明 |
|------|---------|------|
| [generateReport](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L361-L389) | `analysisVariants.filter(v => v.type === 'SNP')` 出现3次；`v.type !== 'SNP'` 出现2次；`v.sampleId === sampleId` 在 sampleTableData 内对每个sample重复 | 同一批 variant 被反复 filter 遍历 |
| [completeAnalysis](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L212-L217) | `analysis.steps.map` 遍历构造 completedSteps | 遍历 steps 数组，每次调用产生新数组 |

---

## 六、可优化的派生计算清单（按优先级排序）

### 🔴 高优先级（影响正确性或显著性能）

| # | 项目 | 所在文件 | 问题类型 | 优化方案 |
|---|------|---------|---------|---------|
| H1 | Dashboard 项目进度条 `Math.random()` | [Dashboard.tsx#L212](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L212) | **BUG：非确定性渲染** | 移除 random，使用确定性的 `project.sampleCount` 或 `project.analysisCount` 计算进度百分比 |
| H2 | Zustand 全量订阅导致跨组件重渲染 | 三个页面组件均直接解构整个 store | **性能：过度重渲染** | 使用 Zustand selector：`useAnalysisStore(state => state.analyses)` 只订阅需要的字段；或使用 `shallow` 比较 |
| H3 | VariantComparison stats 4次filter遍历 | [VariantComparison.tsx#L140-145](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L140-L145) | **性能：O(4n)→O(n)** | 用单次 `reduce()` 同时计算 total/shared/unique/pathogenic |
| H4 | 每样本变异计数 `variants.filter().length` | [VariantComparison.tsx#L282](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L282) | **性能：O(n×m)** | 在 store 中预计算 `variantCountBySampleId: Map<string, number>` 或用 `useMemo` 构建 |
| H5 | `selectedSampleIds.includes()` 在渲染循环中重复调用 | AnalysisWorkbench [L346,L353](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L346), VariantComparison [L263,L270](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L263) | **性能：O(n×m)，且每样本调用2次** | 用 `useMemo(() => new Set(selectedSampleIds), [selectedSampleIds])` 替代，O(1) 查找 |

### 🟡 中优先级（消除重复，提升可维护性）

| # | 项目 | 所在文件 | 问题类型 | 优化方案 |
|---|------|---------|---------|---------|
| M1 | `availableSamples` 跨页面重复 | AnalysisWorkbench + VariantComparison | **代码重复** | 提取为 `useAvailableSamples(projectId, batchId)` 自定义 hook，或 store selector |
| M2 | `filteredBatches` 跨页面重复 | AnalysisWorkbench + VariantComparison | **代码重复** | 提取为 `useFilteredBatches(projectId)` 自定义 hook |
| M3 | ALIGNMENT_TOOLS.find 重复调用 | AnalysisWorkbench 多处 | **代码重复** | 使用已有的 `getToolConfig()` from [toolConfigs.ts#L122](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/shared/toolConfigs.ts#L122)；步骤列表用 `useMemo` 预映射 tool 信息 |
| M4 | `getSampleName` 每次渲染新建且用find | VariantComparison [L138](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L138) | **性能+代码质量** | 构建 `sampleNameMap: Map<string, string>` via `useMemo` |
| M5 | 前后端比对逻辑重复 | VariantComparison fallback vs API `/api/variants/compare` | **架构重复** | 将分组逻辑提取到共享的 `compareVariants(sampleIds, variants)` 纯函数，前端后端都 import 复用 |
| M6 | 前后端统计逻辑重复 | Dashboard fallback vs API `/api/stats/overview` | **架构重复** | 将统计计算提取为共享 `computeOverviewStats(projects, samples, analyses, variants)` 纯函数 |
| M7 | 前后端报告生成重复 | store generateReport vs API `/api/reports` | **架构重复** | 统一走 API 调用，store 不再包含报告生成业务逻辑 |

### 🟢 低优先级（useMemo/代码质量改善）

| # | 项目 | 所在文件 | 优化方案 |
|---|------|---------|---------|
| L1 | `statCards` 数组每次渲染重建 | Dashboard [L42-79](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L42-L79) | `useMemo(() => [...], [stats])` |
| L2 | `recentAnalyses` 每次渲染 slice | Dashboard [L81](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L81) | `useMemo(() => analyses.slice(0, 5), [analyses])` |
| L3 | `activeProjects` 每次渲染 filter+slice | Dashboard [L82](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/Dashboard.tsx#L82) | `useMemo(() => projects.filter(p=>p.status==='active').slice(0,4), [projects])` |
| L4 | `selectedStep`/`selectedToolConfig` 每次渲染 find | AnalysisWorkbench [L39-40](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L39-L40) | `useMemo(() => steps.find(...), [steps, selectedStepId])` |
| L5 | `filteredResults` 每次渲染 filter 链 | VariantComparison [L119-136](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/VariantComparison.tsx#L119-L136) | `useMemo(() => comparisonResults.filter(...), [comparisonResults, searchText, filterType, filterEffect, filterClinical, showSharedOnly, showUniqueOnly])` |
| L6 | 命令行预览字符串 | AnalysisWorkbench [L470-472](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Jupiter/src/pages/AnalysisWorkbench.tsx#L470-L472) | `useMemo(() => ..., [selectedStep])` |
| L7 | `generateReport` 内多次 filter | store [L361-389](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Jupiter/src/store/useAnalysisStore.ts#L361-L389) | 单次遍历 variants 构建 `bySampleId` Map 和 type 计数 |
| L8 | 事件处理函数每次渲染新建 | 各页面的 onClick/onChange 内联箭头函数 | 对传递给子组件的回调使用 `useCallback` |

---

## 七、API Fallback 接入点总览

当前架构中，**页面组件** 和 **store actions** 都存在 mock/API 混合状态。以下是所有需要接入真实 API 并保留 fallback 的位置：

### 7.1 页面组件级（组件直接 fetch）

| 页面 | API 端点 | 当前状态 | Fallback 接入方式 | 接入难度 |
|------|---------|---------|-----------------|---------|
| Dashboard | `GET /api/stats/overview` | ✅ 已有 fetch + fallback（但 fallback 数据粗糙） | 改进 fallback：从 store 数据实时计算各类统计 | ⭐ |
| VariantComparison | `GET /api/variants/compare` | ✅ 已有 fetch + 完整客户端 fallback | 将 fallback 逻辑提取为共享函数复用 | ⭐⭐ |

### 7.2 Store Action 级（store 需改为 fetch + fallback）

| Store Action | API 端点 | 当前实现 | Fallback 接入方式 | 接入难度 |
|-------------|---------|---------|-----------------|---------|
| `fetchProjects` | `GET /api/projects` | `delay(200)` → 使用 MOCK_PROJECTS | fetch + catch 返回 MOCK | ⭐ |
| `fetchBatches` | `GET /api/batches?projectId=` | `delay(200)` → 本地 filter MOCK | fetch + catch 返回本地 filter | ⭐ |
| `fetchSamples` | `GET /api/samples?batchId=&projectId=` | `delay(200)` → 本地 filter MOCK | fetch + catch 返回本地 filter | ⭐ |
| `fetchAnalyses` | `GET /api/analyses?projectId=&batchId=` | `delay(200)` → 使用当前 state | fetch + catch 返回本地数据 | ⭐ |
| `fetchVariants` | `GET /api/variants?analysisId=&sampleIds=` | `delay(200)` → 本地 filter MOCK | fetch + catch 返回本地 filter | ⭐ |
| `fetchReports` | `GET /api/reports?analysisId=` | `delay(200)` → 使用当前 state | fetch + catch 返回本地数据 | ⭐ |
| `createAnalysis` | `POST /api/analyses` | 本地构造对象插入数组 | fetch POST + catch 保留本地创建逻辑 | ⭐⭐ |
| `updateAnalysis` | `PUT /api/analyses/:id` | 本地更新 + 版本管理 | fetch PUT + catch 保留本地更新逻辑 | ⭐⭐ |
| `deleteAnalysis` | `DELETE /api/analyses/:id` | 本地 filter 删除 | fetch DELETE + catch 保留本地删除逻辑 | ⭐⭐ |
| `runAlignment` | `POST /api/align` | 本地生成 mock 结果 | fetch POST + catch 保留 `generateAlignmentResult()` | ⭐⭐ |
| `completeAnalysis` | `PUT /api/analyses/:id` (complete) | 本地状态机更新 | fetch PUT + catch 保留本地状态更新 | ⭐⭐ |
| `generateReport` | `POST /api/reports` | 本地生成完整报告对象 | fetch POST + catch 保留本地生成逻辑 | ⭐⭐ |
| `createProject` | `POST /api/projects` | 本地构造对象插入 | fetch POST + catch 保留本地创建 | ⭐⭐ |
| `updateProject` | `PUT /api/projects/:id` | 本地 map 更新 | fetch PUT + catch 保留本地更新 | ⭐⭐ |
| `deleteProject` | `DELETE /api/projects/:id` | 本地级联删除 | fetch DELETE + catch 保留级联删除 | ⭐⭐ |
| `createSample` | `POST /api/samples` | 本地生成序列+插入 | fetch POST + catch 保留本地生成 | ⭐⭐ |
| `updateSample` | `PUT /api/samples/:id` | 本地 map 更新 | fetch PUT + catch 保留本地更新 | ⭐⭐ |
| `deleteSample` | `DELETE /api/samples/:id` | 本地 filter 删除 + 清理 selectedSampleIds | fetch DELETE + catch 保留本地删除 | ⭐⭐ |
| `createBatch` | `POST /api/batches` | 本地构造插入 | fetch POST + catch 保留本地创建 | ⭐⭐ |
| `updateBatch` | `PUT /api/batches/:id` | 本地 map 更新 | fetch PUT + catch 保留本地更新 | ⭐⭐ |
| `deleteBatch` | `DELETE /api/batches/:id` | 本地级联清理 | fetch DELETE + catch 保留本地级联 | ⭐⭐ |

### 7.3 推荐的 API Client 抽象模式

建议创建统一的 API client 层（如 `src/api/client.ts`），封装 fetch + fallback 模式：

```typescript
// 伪代码：推荐的统一封装模式
async function apiCall<T>(
  endpoint: string,
  options?: RequestInit,
  fallback?: () => Promise<T>
): Promise<T> {
  try {
    const res = await fetch(endpoint, {
      headers: { 'Content-Type': 'application/json' },
      ...options,
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    if (!data.success) throw new Error(data.message);
    return data.data;
  } catch (error) {
    if (fallback) return fallback();
    throw error;
  }
}
```

---

## 八、推荐优化实施顺序

```
Phase 1 (修复 BUG)
  └─ H1: 移除 Dashboard 进度条的 Math.random()

Phase 2 (性能关键路径)
  ├─ H2: Zustand selector 改造（避免全量订阅）
  ├─ H3: stats 四次遍历 → 单次 reduce
  ├─ H4: 预计算样本变异计数 Map
  └─ H5: selectedSampleIds → Set

Phase 3 (消除跨页面重复)
  ├─ M1+M2: 提取 useAvailableSamples / useFilteredBatches hooks
  ├─ M3: 使用 getToolConfig() 替代散落的 ALIGNMENT_TOOLS.find
  └─ M4: 预构建 sampleNameMap

Phase 4 (前后端逻辑统一)
  ├─ M5: 提取 compareVariants 为共享纯函数
  ├─ M6: 提取 computeOverviewStats 为共享纯函数
  └─ M7: 统一报告生成走 API

Phase 5 (代码质量)
  └─ L1~L8: useMemo/useCallback 包裹派生值和回调

Phase 6 (API 接入)
  └─ 按 7.2 节为所有 store actions 接入 fetch + fallback
```
