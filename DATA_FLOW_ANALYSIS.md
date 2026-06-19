# 页面数据流分析与优化建议

## 概述

本文档追踪 Dashboard、AnalysisWorkbench、VariantComparison 三个核心页面从用户交互到状态变更再到 UI 重渲染的完整路径，识别组件内派生计算、重复计算问题，并提供优化建议和 API fallback 接入点清单。

**状态管理架构**：使用 Zustand ([useAnalysisStore.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts)) 作为全局状态管理，Mock 数据初始化于 [mockData.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/shared/mockData.ts)，后端 API 定义于 [api/index.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/api/index.ts)。

---

## 一、Dashboard 页面

**文件位置**：[Dashboard.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx)

### 1.1 数据流路径

```
用户交互
  ├─ 点击"新建分析"按钮 → navigate('/workbench') → 路由跳转（无状态变更）
  ├─ 点击统计卡片 → Link 导航 → 路由跳转
  └─ 页面加载 → useEffect 触发
       └─ fetch('/api/stats/overview')
            ├─ 成功 → setStats(data.data) → 重渲染
            └─ 失败 → setStats(mockFallback) → 重渲染
```

### 1.2 状态来源

| 状态 | 来源 | 类型 |
|------|------|------|
| `projects`, `analyses`, `samples`, `variants` | Zustand Store | 全局派生 |
| `stats` | 组件 useState + API/fallback | 本地 |
| `loading` | 组件 useState | 本地 UI 状态 |

### 1.3 组件内派生计算清单

| 派生数据 | 位置 | 计算时机 | 复杂度 |
|----------|------|----------|--------|
| `statCards` | [第42-79行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L42-L79) | 每次渲染重新构建数组 | O(1) - 固定4项 |
| `recentAnalyses` | [第81行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L81) | 每次渲染 `analyses.slice(0, 5)` | O(1) - 只取前5个 |
| `activeProjects` | [第82行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L82) | 每次渲染 `projects.filter().slice(0, 4)` | O(n) - n为项目数 |
| SNP占比宽度 | [第235行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L235) | render中内联计算 `(snp/total)*100` | O(1) |
| Indel占比宽度 | [第245行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L245) | render中内联计算 | O(1) |
| 致病性占比宽度 | [第255行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L255) | render中内联计算 | O(1) |
| 项目进度条 | [第212行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L212) | render中 `Math.random()` 生成随机进度 | O(1) - 但有副作用 |

### 1.4 重复计算/问题点

| 问题 | 位置 | 描述 | 影响 |
|------|------|------|------|
| **进度条随机值** | [第212行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41-618_Saturn/src/pages/Dashboard.tsx#L212) | `Math.random()` 在 render 中调用，每次重渲染进度条都跳动 | 用户体验差，且违反 React 纯渲染原则 |
| **百分比计算重复** | 第235/245/255行 | 3次独立除法计算百分比，`stats.variants.total` 作为分母被重复读取 | 微小但可优化 |
| **useEffect 依赖问题** | [第40行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L40) | 依赖 `[analyses.length, samples.length, variants.length]`，当 store 数据变化会重新请求 API | 可能导致不必要的重复请求；fallback 中 hardcode 了固定数字(12/60/20)与真实数据不一致 |

### 1.5 API Fallback 接入点

| API端点 | Fallback位置 | Fallback策略 | 问题 |
|---------|-------------|-------------|------|
| `GET /api/stats/overview` | [第28-34行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L28-L34) | catch 块中硬编码 stats，部分字段使用 store 数据的 length | pathogenic/snp/indel 使用硬编码值(12/60/20)，与实际 variants 数据不一致；samples.byProject 为空数组 |

---

## 二、AnalysisWorkbench 页面

**文件位置**：[AnalysisWorkbench.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx)

### 2.1 数据流路径

```
用户交互
  ├─ 输入分析名称/描述 → setAnalysisName/setAnalysisDescription → 本地状态更新 → 重渲染
  ├─ 选择项目/批次 → setSelectedProjectId/setSelectedBatchId
  │    └─ availableSamples 重新计算 → 样本列表重渲染
  ├─ 点击"+"添加步骤 → setEditorMode('select')
  ├─ 选择工具 → addStep(toolId)
  │    └─ 查找工具配置 → 创建新step → setSteps/setSelectedStepId/setSelectedTool → 重渲染
  ├─ 点击已有步骤 → setSelectedStepId/setEditorMode('configure')
  │    └─ selectedStep/selectedToolConfig 重新计算
  ├─ 修改参数 → updateStepParameter → setSteps 更新 → 命令行预览重计算
  ├─ 删除步骤 → removeStep → setSteps 过滤 → 重渲染
  ├─ 勾选样本 → setSelectedSampleIds 追加/移除 → 重渲染
  ├─ 点击"运行分析" → runAnalysis()
  │    ├─ 校验表单
  │    ├─ createAnalysis() → store action → analyses 数组更新 → currentAnalysis 设置
  │    ├─ 循环 runAlignment() × steps.length → 每次生成 alignmentResults
  │    └─ completeAnalysis() → 更新 analysis 状态为 completed → 自动 generateReport()
  │         └─ reports 数组更新 → 重渲染
  ├─ 保存模板 → saveAsTemplate() → localStorage 或 store action
  ├─ 重置 → resetForm() → 清空所有本地状态 + store clearSelection
  └─ 版本历史按钮 → setShowVersionHistory 切换显示
```

### 2.2 状态来源

| 状态 | 来源 | 类型 |
|------|------|------|
| `samples`, `projects`, `batches`, `analyses`, `alignmentResults` | Zustand Store | 全局 |
| `selectedSampleIds`, `setSelectedSampleIds` | Zustand Store | 全局选择状态 |
| `currentAnalysis`, `setCurrentAnalysis` | Zustand Store | 全局当前分析 |
| `createAnalysis`, `updateAnalysis`, `runAlignment`, `completeAnalysis`, `saveAnalysisTemplate`, `loading`, `error` | Zustand Store | 全局 actions/状态 |
| `analysisName`, `analysisDescription`, `selectedProjectId`, `selectedBatchId` | 组件 useState | 本地表单状态 |
| `steps`, `selectedStepId`, `editorMode`, `selectedTool`, `showVersionHistory` | 组件 useState | 本地UI状态 |

### 2.3 组件内派生计算清单

| 派生数据 | 位置 | 计算时机 | 复杂度 |
|----------|------|----------|--------|
| `availableSamples` | [第33-37行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L33-L37) | 每次渲染根据 batchId/projectId 过滤 samples | O(n) |
| `selectedStep` | [第39行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L39) | 每次渲染 `steps.find()` | O(m) - m为步骤数 |
| `selectedToolConfig` | [第40行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L40) | 每次渲染 `ALIGNMENT_TOOLS.find()` | O(t) - t为工具数(8个) |
| `filteredBatches` | [第172-174行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L172-L174) | 每次渲染根据 projectId 过滤 batches | O(b) |
| 命令行预览字符串 | [第470-472行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L470-L472) | render 中 Object.entries + map + join | O(p) - p为参数量 |
| 步骤进度百分比 | [第527行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L527) | render 中内联计算 | O(1) |
| 循环内工具查找 | [第93/95行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L93-L95) | runAnalysis 执行时 steps.map 内两次 `ALIGNMENT_TOOLS.find()` | O(m*t) |
| 渲染时工具查找 | [第299行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L299) | steps.map 渲染时每个 step 调用 `ALIGNMENT_TOOLS.find()` | O(m*t) - 每次渲染都执行 |
| 默认参数构建 | [第46-49行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L46-L49) | addStep 时执行 forEach | O(p) - 仅添加时执行一次 |

### 2.4 重复计算/问题点

| 问题 | 位置 | 描述 | 影响 |
|------|------|------|------|
| **ALIGNMENT_TOOLS.find() 重复调用** | 第40/93/95/299行 | selectedToolConfig、runAnalysis中2次、渲染列表中共计4+处重复线性查找 | 工具固定为8个影响不大，但代码冗余；可预构建 Map 索引 |
| **命令行预览每次重渲染都重新计算** | 第470-472行 | 即使参数未变，只要组件重渲染就重新 Object.entries().map().join() | 参数量少影响小，但可用 useMemo 优化 |
| **availableSamples 无缓存** | 第33-37行 | 每次渲染都重新 filter samples | 样本数多时 O(n) 开销；selectedProjectId/selectedBatchId 不变时结果不变 |
| **filteredBatches 无缓存** | 第172-174行 | 每次渲染重新 filter batches | 同上 |
| **runAnalysis 中随机生成结果** | 第120-129行 | completeAnalysis 使用 Math.random() 生成结果摘要 | 结果不可复现；实际生产应来自后端 |
| **saveAsTemplate 分支逻辑重复** | 第134-157行 | currentAnalysis 存在时调用 store，不存在时直接写 localStorage，但两者写入结构不一致（一个有parametersSnapshot一个是空对象） | 逻辑不一致，模板加载可能出问题 |
| **addStep 使用 Date.now() 作为 ID** | 第52行 | `id: 'step_' + Date.now()` | 快速连续添加可能产生重复ID |
| **runAnalysis 中 alert 阻塞 UI** | 第79/131行 | 表单校验和完成提示使用 alert() | 用户体验差，应使用 toast/notification |

### 2.5 API Fallback 接入点

| Store Action | 当前实现 | 接入点位置 | 建议 |
|-------------|---------|-----------|------|
| `runAlignment` | [第174-187行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L174-L187) | store 内直接 delay + generateAlignmentResult | 应改为 `fetch('/api/align', { method: 'POST', body })`，catch 中保留现有 mock 逻辑 |
| `createAnalysis` | [第253-292行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L253-L292) | store 内直接 delay + 构建对象 | 应 POST 到 `/api/analyses`，catch 时 fallback 到本地构建 |
| `updateAnalysis` | [第294-334行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L294-L334) | store 内直接更新 | 应 PUT 到 `/api/analyses/:id`，catch 时本地乐观更新 |
| `completeAnalysis` | [第189-251行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L189-L251) | store 内 delay + 随机数据 | 应调用后端 API 获取真实结果，catch 时 fallback 到随机生成 |
| `fetchProjects/Batches/Samples/Variants/Reports` | 第121-172行 | 已定义但当前只是 delay + 返回 MOCK 数据 | 应替换为真实 fetch 调用，catch 时 fallback 到 MOCK 数据 |

---

## 三、VariantComparison 页面

**文件位置**：[VariantComparison.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx)

### 3.1 数据流路径

```
用户交互
  ├─ 选择项目 → setSelectedProjectId → 清空批次/已选样本 → availableSamples/filteredBatches 重算
  ├─ 选择批次 → setSelectedBatchId → 清空已选样本 → availableSamples 重算
  ├─ 勾选/取消样本 → setSelectedSampleIds 数组变更
  │    └─ useEffect([selectedSampleIds, variants]) 触发
  │         ├─ fetch('/api/variants/compare?sampleIds=...')
  │         │    ├─ 成功 → setComparisonResults(data.data.items)
  │         │    └─ 失败 → 本地构建 variantMap → 聚合 → setComparisonResults(results)
  │         └─ setLoading 状态切换
  ├─ 输入搜索词 → setSearchText → filteredResults 重算
  ├─ 切换筛选条件(类型/影响/临床) → setFilterXxx → filteredResults 重算
  ├─ 勾选"仅共有"/"仅特有" → setShowSharedOnly/setShowUniqueOnly (互斥) → filteredResults 重算
  ├─ 点击表格行 → setSelectedVariant → Modal 弹出
  ├─ 点击"眼睛"按钮 → e.stopPropagation + setSelectedVariant → Modal 弹出
  ├─ 关闭 Modal → setSelectedVariant(null)
  ├─ 点击"导出结果" → handleExportResults → 生成 CSV 并触发下载
  └─ 点击"导出详情" → handleExportVariantDetail → 生成 JSON 并触发下载
```

### 3.2 状态来源

| 状态 | 来源 | 类型 |
|------|------|------|
| `samples`, `variants`, `projects`, `batches` | Zustand Store | 全局数据 |
| `selectedSampleIds`, `setSelectedSampleIds` | Zustand Store | 全局选择状态（与AnalysisWorkbench共享！） |
| `selectedProjectId`, `selectedBatchId` | 组件 useState | 本地筛选 |
| `searchText`, `filterType`, `filterEffect`, `filterClinical` | 组件 useState | 本地搜索/筛选 |
| `showSharedOnly`, `showUniqueOnly` | 组件 useState | 本地显示筛选 |
| `selectedVariant`, `showFilters` | 组件 useState | 本地 UI 状态 |
| `comparisonResults`, `loading` | 组件 useState | 本地 API 结果 |

### 3.3 组件内派生计算清单

| 派生数据 | 位置 | 计算时机 | 复杂度 |
|----------|------|----------|--------|
| `availableSamples` | [第60-64行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L60-L64) | 每次渲染过滤 samples | O(n) |
| `filteredBatches` | [第66-68行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L66-L68) | 每次渲染过滤 batches | O(b) |
| `filteredResults` | [第119-136行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L119-L136) | 每次渲染链式 filter（搜索词+类型+影响+临床+共享/特有） | O(k) - k为比较结果数 |
| `stats` | [第140-145行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L140-L145) | 每次渲染4次独立 `comparisonResults.filter()` 统计 total/shared/unique/pathogenic | O(k) × 4 = **O(4k)** |
| `getSampleName()` | [第138行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L138) | 每次调用 `samples.find()`；在已选样本列表和 Modal 中多次调用 | O(n) × 调用次数 |
| 每个样本的变异计数 | [第282行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L282) | 样本列表渲染时每个样本调用 `variants.filter(v => v.sampleId === sample.id).length` | **O(n×v)** - n为显示样本数(最多20)，v为总变异数(80) → 最坏 20×80=1600次比较/渲染 |
| Variant fallback 聚合逻辑 | [第87-110行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L87-L110) | API 失败时执行：双 forEach + Map 聚合 | O(s×v) - s为已选样本数，v为每样本平均变异数 |
| 质量分数格式化 | [第476行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L476) | render 中 `quality.toFixed(0)` | O(1) |
| AF 百分比格式化 | [第478行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L478) | render 中 `(alleleFrequency * 100).toFixed(1)` | O(1) |
| 位置格式化 | [第458行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L458) | render 中 `position.toLocaleString()` | O(1) |
| Modal 中 AF 格式化 | [第594行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L594) | render 中 `(alleleFrequency * 100).toFixed(2)` | O(1) |
| Modal 中 clinicalSig replace | [第575行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L575) | render 中 `clinicalSignificance.replace('_', ' ')` | ⚠️ **只替换第一个下划线**！`likely_pathogenic` 会变成 `likely pathogenic`？不，只会替换第一个→ `likely_pathogenic` 变 `likely pathogenic`？不对，`'likely_pathogenic'.replace('_', ' ')` 结果是 `'likely pathogenic'`——等等，这个是对的因为只有一个下划线。但 `replace` 不带正则只替换第一个匹配，这里确实只有一个下划线所以没问题，但使用 `replaceAll` 或正则 `/g` 更安全。 |
| CSV 导出数据构建 | [第152-166行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L152-L166) | 点击导出时 comparisonResults.map | O(k) - 仅导出时执行 |

### 3.4 重复计算/问题点

| 问题 | 位置 | 描述 | 影响 | 严重度 |
|------|------|------|------|--------|
| **样本变异计数 O(n×v)** | [第282行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L282) | 每个样本渲染都执行 `variants.filter().length` 全表扫描 | 当前80个变异×20样本=1600次比较/渲染；数据量增大时性能下降明显 | 🔴 高 |
| **stats 四次遍历** | [第141-145行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L141-L145) | total/shared/unique/pathogenic 各做一次 filter().length，遍历 comparisonResults 4次 | 可用单次 reduce 聚合，减少到 O(k) 单次遍历 | 🟡 中 |
| **getSampleName 重复 find** | 第138行，调用处第297/513行 | 每次调用都在 samples 数组中线性查找；已选样本列表中每个样本都调用一次 | 可预构建 sampleMap (id→name) 实现 O(1) 查找 | 🟡 中 |
| **Fallback 逻辑与后端完全重复** | 对比[第87-110行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L87-L110) vs [api/index.ts第224-247行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/api/index.ts#L224-L247) | fallback 的 variantMap 构建和 ComparisonResult 组装逻辑与后端 `/api/variants/compare` 完全重复代码 | 维护成本高，两边逻辑修改需同步；建议提取到共享工具函数 | 🔴 高 |
| **selectedSampleIds 全局共享** | store 中 selectedSampleIds | 此页面与 AnalysisWorkbench 共用 store 中的 selectedSampleIds | 离开页面再回来样本选择状态保留（有时是期望的），但 AnalysisWorkbench 的 resetForm 会清空它导致此页面受影响；可能造成页面间状态污染 | 🟡 中 |
| **filteredResults 无 useMemo** | 第119-136行 | 每次渲染都重新执行多重 filter，即使搜索/筛选条件未变 | 结果集大时每次键入都全量过滤 | 🟡 中 |
| **availableSamples/filteredBatches 无缓存** | 第60-68行 | 同 AnalysisWorkbench，每次渲染都 filter | 依赖未变时不会重新计算，可 useMemo | 🟢 低 |
| **slice(0,20) 硬截断无分页** | [第259行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L259) | `availableSamples.slice(0, 20)` 写死只显示前20个样本 | 用户无法选择第21个及以后的样本；没有"加载更多"或搜索样本功能 | 🟡 中 |
| **slice(0,15) 硬截断** | [AnalysisWorkbench第342行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/AnalysisWorkbench.tsx#L342) | 同上，workbench 也只显示15个样本 | 同上 | 🟢 低 |
| **导出使用 alert 提示** | 第149/174行 | 导出成功/失败使用 alert() | 用户体验差 | 🟢 低 |
| **搜索不支持多字段组合** | 第121-128行 | gene/chromosome/position/proteinChange 是 OR 逻辑，但不支持高级搜索 | 功能问题，非性能问题 | 🟢 低 |

### 3.5 API Fallback 接入点

| API端点 | Fallback位置 | Fallback策略 | 问题 |
|---------|-------------|-------------|------|
| `GET /api/variants/compare?sampleIds=...` | [第78-114行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L78-L114) | catch 块中本地构建 variantMap 聚合计算 | ⚠️ 代码与后端重复；后端返回 PaginatedResponse 包含 `{items, total, page, pageSize, totalPages}`，前端直接取 `data.data.items`，但 fallback 返回的是裸数组——**结构不一致**！fallback 应该是 `{items: results, total: results.length, ...}` 或者前端取数据时要做兼容处理。当前 fallback 能工作是因为直接 setComparisonResults(results) 而不是 data.data.items，说明代码中 fallback 路径走的是不同分支，API 成功时取 `data.data.items`，失败时直接 set results——这是隐式的结构不匹配。 |

---

## 四、可优化的派生计算清单（按优先级排序）

### P0 - 高优先级（明显性能问题或代码质量问题）

| 编号 | 页面 | 计算项 | 当前问题 | 优化方案 |
|------|------|--------|---------|---------|
| OPT-001 | VariantComparison | 样本变异计数（[第282行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L282)） | O(n×v) 重复 filter | 预构建 `variantCountBySampleId: Map<string, number>` 或使用 useMemo 单次 reduce 统计 |
| OPT-002 | VariantComparison | Fallback 逻辑（[第87-110行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L87-L110)） | 与后端代码完全重复 | 提取到共享工具函数（如 `shared/variantUtils.ts`），前后端共用；统一返回结构为 PaginatedResponse |
| OPT-003 | Dashboard | 进度条随机值（[第212行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L212)） | render 中 Math.random() 导致每次渲染跳动 | 使用项目真实进度数据，或将随机值移入 useState/useMemo 中只生成一次 |
| OPT-004 | VariantComparison | API 响应结构不一致 | 成功响应取 `data.data.items`，fallback 直接用数组 | 统一 fallback 返回 PaginatedResponse 结构，或在 fetch 层统一适配 |

### P1 - 中优先级（性能优化 & 代码清洁度）

| 编号 | 页面 | 计算项 | 当前问题 | 优化方案 |
|------|------|--------|---------|---------|
| OPT-005 | VariantComparison | stats 统计（[第140-145行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L140-L145)） | 4次 filter 遍历 | 单次 reduce 聚合：`comparisonResults.reduce((acc, r) => {...}, {total:0, shared:0, unique:0, pathogenic:0})` |
| OPT-006 | 多页面 | getSampleName/find 操作 | 重复线性查找 | 预构建 Map: `const sampleMap = useMemo(() => new Map(samples.map(s => [s.id, s])), [samples])` |
| OPT-007 | AnalysisWorkbench | ALIGNMENT_TOOLS.find() 多处调用 | 4+处重复线性查找 | 预构建 `toolMap: Map<AlignmentTool, AlignmentToolConfig>` 在模块作用域或 useMemo 中 |
| OPT-008 | VariantComparison | filteredResults 多重 filter | 每次渲染全量过滤 | 使用 `useMemo(() => comparisonResults.filter(...), [comparisonResults, searchText, filterType, filterEffect, filterClinical, showSharedOnly, showUniqueOnly])` |
| OPT-009 | Workbench/Variant | availableSamples/filteredBatches | 每次渲染 filter | 使用 useMemo 缓存，依赖项为 [samples, selectedBatchId, selectedProjectId] 和 [batches, selectedProjectId] |
| OPT-010 | AnalysisWorkbench | 命令行预览字符串 | 每次渲染重新构建 | 使用 useMemo 依赖 [selectedStep, selectedToolConfig] |

### P2 - 低优先级（代码质量 & 小问题修复）

| 编号 | 页面 | 计算项 | 当前问题 | 优化方案 |
|------|------|--------|---------|---------|
| OPT-011 | Dashboard | 变异百分比三次独立计算 | 重复计算比例 | useMemo 或放入 stats 对象中 |
| OPT-012 | AnalysisWorkbench | addStep 使用 Date.now() 生成 ID | 快速点击可能重复 | 使用 crypto.randomUUID() 或自增 ID |
| OPT-013 | AnalysisWorkbench | saveAsTemplate 分支逻辑不一致 | 两个分支写入结构不同 | 统一模板结构，复用同一套保存逻辑 |
| OPT-014 | VariantComparison | slice(0,20) 硬截断样本 | 无法访问更多样本 | 增加样本搜索或分页/虚拟滚动 |
| OPT-015 | VariantComparison | Modal 中 replace('_', ' ') | 只替换第一个下划线（当前无影响但不安全） | 使用 replaceAll('_', ' ') 或正则替换 |
| OPT-016 | 多页面 | alert() 提示 | 阻塞 UI，体验差 | 引入 toast/notification 组件库 |
| OPT-017 | VariantComparison | selectedSampleIds 跨页面共享 | AnalysisWorkbench.resetForm 会清空 | 考虑页面级状态隔离，或离开页面时恢复 |
| OPT-018 | AnalysisWorkbench | runAnalysis 中 runAlignment 串行等待 | for 循环 await 每个步骤 | 实际生产中可能需要并行或后端流水线；当前可改为显示实时进度 |

### P0/P1 优化示例代码

**OPT-001: 样本变异计数优化（VariantComparison）**

```tsx
// Before (line 282):
{variants.filter(v => v.sampleId === sample.id).length} 变异

// After:
const variantCountBySampleId = useMemo(() => {
  const map = new Map<string, number>();
  variants.forEach(v => {
    map.set(v.sampleId, (map.get(v.sampleId) || 0) + 1);
  });
  return map;
}, [variants]);

// Usage:
{variantCountBySampleId.get(sample.id) || 0} 变异
```

**OPT-005: stats 单次遍历优化（VariantComparison）**

```tsx
// Before (lines 140-145):
const stats = {
  total: comparisonResults.length,
  shared: comparisonResults.filter(r => r.isShared).length,
  unique: comparisonResults.filter(r => r.isUnique).length,
  pathogenic: comparisonResults.filter(r => r.variant.clinicalSignificance === 'pathogenic').length,
};

// After:
const stats = useMemo(() => {
  return comparisonResults.reduce((acc, r) => ({
    total: acc.total + 1,
    shared: acc.shared + (r.isShared ? 1 : 0),
    unique: acc.unique + (r.isUnique ? 1 : 0),
    pathogenic: acc.pathogenic + (r.variant.clinicalSignificance === 'pathogenic' ? 1 : 0),
  }), { total: 0, shared: 0, unique: 0, pathogenic: 0 });
}, [comparisonResults]);
```

**OPT-007: 工具 Map 预构建（AnalysisWorkbench）**

```tsx
// Add at module level (toolConfigs.ts already exports getToolConfig, use it consistently):
// In toolConfigs.ts:
export const TOOL_MAP = new Map(ALIGNMENT_TOOLS.map(t => [t.id, t]));
export const getToolConfig = (toolId: AlignmentTool) => TOOL_MAP.get(toolId);

// Replace all ALIGNMENT_TOOLS.find(t => t.id === xxx) with getToolConfig(xxx)
```

---

## 五、API Fallback 接入点完整清单

### 5.1 已有 HTTP 调用 + Fallback 的接入点

| 页面/组件 | API端点 | 当前Fallback位置 | Fallback质量 | 需修复问题 |
|-----------|---------|----------------|-------------|-----------|
| Dashboard | `GET /api/stats/overview` | [Dashboard.tsx 第28-34行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/pages/Dashboard.tsx#L28-L34) | 🟡 部分：hardcode 了snp/indel/pathogenic数值，byProject为空 | 使用 store 中 variants 数据计算真实统计值，而非硬编码12/60/20 |
| VariantComparison | `GET /api/variants/compare?sampleIds=` | [VariantComparison.tsx 第87-110行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/pages/VariantComparison.tsx#L87-L110) | 🟡 功能可用但：①代码与后端重复 ②返回结构与PaginatedResponse不一致 ③未处理分页 | 提取共享函数；统一返回 `{items, total, page, pageSize, totalPages}` |

### 5.2 Store Action 需接入真实 API 的接入点

以下 actions 当前使用 mock 数据 + delay，需要接入真实 API 并在 catch 中保留现有 mock 逻辑作为 fallback：

| Store Action | API端点 | HTTP方法 | 当前位置 | Fallback建议 |
|-------------|---------|---------|---------|-------------|
| `fetchProjects` | `/api/projects` | GET | [useAnalysisStore.ts 第121-125行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L121-L125) | catch 时返回 MOCK_PROJECTS |
| `fetchBatches(projectId)` | `/api/batches?projectId=` | GET | [第127-134行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L127-L134) | catch 时返回 MOCK_BATCHES 过滤 |
| `fetchSamples(batchId, projectId)` | `/api/samples?batchId=&projectId=` | GET | [第136-143行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L136-L143) | catch 时返回 MOCK_SAMPLES 过滤 |
| `fetchAnalyses(projectId, batchId)` | `/api/analyses?projectId=&batchId=` | GET | [第145-152行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L145-L152) | catch 时返回当前 store 中已有的 analyses |
| `fetchVariants(analysisId, sampleIds)` | `/api/variants?analysisId=&sampleIds=` | GET | [第154-163行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L154-L163) | catch 时返回 MOCK_VARIANTS 过滤 |
| `fetchReports(analysisId)` | `/api/reports?analysisId=` | GET | [第165-172行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L165-L172) | catch 时返回当前 reports |
| `runAlignment(toolId, params, sampleIds)` | `/api/align` | POST | [第174-187行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L174-L187) | catch 时保留 generateAlignmentResult 逻辑 |
| `createAnalysis(data)` | `/api/analyses` | POST | [第253-292行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L253-L292) | catch 时保留本地构建逻辑（乐观创建） |
| `updateAnalysis(id, data)` | `/api/analyses/:id` | PUT | [第294-334行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L294-L334) | catch 时回滚到之前状态或保留乐观更新并提示 |
| `completeAnalysis(id, resultData)` | （后端驱动或轮询） | PUT/WebSocket | [第189-251行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L189-L251) | 实际应轮询 GET `/api/analyses/:id` 状态，catch 时本地 mock 完成 |
| `generateReport(analysisId)` | `/api/reports` | POST | [第336-446行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L336-L446) | catch 时保留本地生成报告逻辑 |
| `createProject(data)` | `/api/projects` | POST | [第448-471行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L448-L471) | catch 时本地乐观创建 |
| `createSample(data)` | `/api/samples` | POST | [第473-499行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L473-L499) | catch 时本地乐观创建 |
| `createBatch(data)` | `/api/batches` | POST | [第600-618行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L600-L618) | catch 时本地乐观创建 |
| `deleteAnalysis(id)` | `/api/analyses/:id` | DELETE | [第527-536行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L527-L536) | catch 时本地乐观删除 |
| `deleteProject(id)` | `/api/projects/:id` | DELETE | [第538-553行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L538-L553) | catch 时回滚 |
| `deleteSample(id)` | `/api/samples/:id` | DELETE | [第555-563行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L555-L563) | catch 时回滚 |
| `deleteBatch(id)` | `/api/batches/:id` | DELETE | [第634-645行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L634-L645) | catch 时回滚 |
| `saveAnalysisTemplate(name)` | localStorage | - | [第565-583行](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Saturn/src/store/useAnalysisStore.ts#L565-L583) | 可考虑 POST `/api/templates` 持久化，localStorage 为 fallback |

### 5.3 API 层统一 Fetcher 建议

建议创建统一的 API 客户端层，处理：
1. baseURL 配置
2. 请求/响应拦截
3. 统一错误处理
4. 自动 fallback 到 mock 数据
5. 响应结构统一适配（PaginatedResponse 解包）

```tsx
// 建议新增 src/api/client.ts
const API_BASE = import.meta.env.VITE_API_BASE || '';
const USE_MOCK_FALLBACK = true;

export async function apiFetch<T>(
  endpoint: string,
  options?: RequestInit,
  mockFallback?: () => T
): Promise<T> {
  try {
    const res = await fetch(`${API_BASE}${endpoint}`, {
      headers: { 'Content-Type': 'application/json' },
      ...options,
    });
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const data = await res.json();
    if (!data.success) throw new Error(data.message);
    return data.data;
  } catch (err) {
    if (USE_MOCK_FALLBACK && mockFallback) {
      console.warn(`API ${endpoint} failed, using mock fallback:`, err);
      return mockFallback();
    }
    throw err;
  }
}
```

---

## 六、跨页面状态依赖图

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Zustand Store                               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ │
│  │ projects │ │ batches  │ │ samples  │ │ analyses │ │ variants │ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ │
│       │            │            │            │            │        │
│  ┌────▼────────────▼────────────▼────────────▼────────────▼─────┐ │
│  │  selectedSampleIds (全局共享！)  currentAnalysis  loading/error│ │
│  └───────────────────────────────────────────────────────────────┘ │
│       │            │            │            │            │        │
└───────┼────────────┼────────────┼────────────┼────────────┼────────┘
        │            │            │            │            │
        ▼            ▼            ▼            ▼            ▼
┌──────────────┐ ┌──────────────────────┐ ┌──────────────────────┐
│  Dashboard   │ │  AnalysisWorkbench   │ │  VariantComparison   │
│              │ │                      │ │                      │
│ stats (API)  │ │ analysisName/Desc    │ │ selectedProjectId    │
│ loading      │ │ selectedProjectId    │ │ selectedBatchId      │
│              │ │ selectedBatchId      │ │ searchText           │
│ * statCards  │ │ steps[]              │ │ filterType/Effect/Cl │
│ * recent     │ │ selectedStepId       │ │ showShared/Unique    │
│ * activeProj │ │ editorMode           │ │ comparisonResults    │
│ * 百分比计算  │ │ selectedTool         │ │ selectedVariant      │
│ * Math.random│ │ showVersionHistory   │ │ loading              │
│   进度条!    │ │                      │ │                      │
│              │ │ * availableSamples   │ │ * availableSamples   │
│              │ │ * selectedStep       │ │ * filteredBatches    │
│              │ │ * selectedToolConfig │ │ * filteredResults    │
│              │ │ * filteredBatches    │ │ * stats (×4 filter!) │
│              │ │ * 命令行预览         │ │ * 样本变异计数 O(nv)!│
│              │ │ * runAnalysis 中重复 │ │ * fallback与后端重复!│
│              │ │   ALIGNMENT_TOOLS    │ │                      │
│              │ │   .find()            │ │                      │
└──────────────┘ └──────────────────────┘ └──────────────────────┘
        │                               │
        ▼                               ▼
┌──────────────────────────────────────────────────────────────────┐
│                        后端 API (Express)                        │
│  /api/stats/overview  /api/analyses  /api/variants/compare       │
│  /api/align          /api/reports   ...                          │
└──────────────────────────────────────────────────────────────────┘
```

---

## 七、总结

### 关键发现

1. **最严重的性能问题**是 VariantComparison 页面中样本列表渲染时的 O(n×v) 变异计数（[OPT-001](#opt-001---高优先级明显性能问题或代码质量问题)），以及 fallback 代码与后端完全重复（[OPT-002](#opt-001---高优先级明显性能问题或代码质量问题)）。

2. **最常见的重复模式**是：
   - 每次渲染重新执行 `Array.filter()`/`Array.find()` 而不使用 `useMemo` 缓存
   - 多处重复 `ALIGNMENT_TOOLS.find()` 和 `samples.find()` 线性查找
   - stats 统计多次遍历同一数组（可合并为单次 reduce）

3. **API Fallback 现状**：
   - Dashboard 和 VariantComparison 有局部 fetch + catch fallback 实现
   - Store 中的 CRUD actions 全部使用 mock 数据 + setTimeout，尚未接入真实 HTTP 调用
   - Fallback 代码与后端代码存在逻辑重复，建议提取共享工具函数
   - 部分 fallback 返回的数据结构与后端 API 的 PaginatedResponse 不一致

4. **渲染副作用问题**：Dashboard 项目进度条在 render 中调用 `Math.random()`，违反 React 纯函数原则，导致每次重渲染视觉跳动。

5. **状态共享问题**：`selectedSampleIds` 是全局状态，AnalysisWorkbench 和 VariantComparison 两个页面共用，`resetForm()` 会跨页面清空选择，可能导致意外行为。
