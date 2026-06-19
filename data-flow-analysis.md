# 基因组分析工作台 - 数据流分析报告

## 目录
1. [架构概述](#架构概述)
2. [Dashboard 页面数据流](#dashboard-页面数据流)
3. [AnalysisWorkbench 页面数据流](#analysisworkbench-页面数据流)
4. [VariantComparison 页面数据流](#variantcomparison-页面数据流)
5. [派生数据计算清单](#派生数据计算清单)
6. [重复计算识别与优化建议](#重复计算识别与优化建议)
7. [API Fallback 接入点](#api-fallback-接入点)

---

## 架构概述

### 技术栈
- **状态管理**: Zustand ([useAnalysisStore.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts))
- **路由**: React Router
- **后端 API**: Express ([api/index.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/api/index.ts))
- **数据源**: Mock 数据 ([mockData.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/shared/mockData.ts))

### 全局 Store 结构
```typescript
interface AnalysisState {
  projects: Project[];
  batches: Batch[];
  samples: Sample[];
  analyses: AnalysisRecord[];
  variants: Variant[];
  reports: AnalysisReport[];
  currentAnalysis: AnalysisRecord | null;
  alignmentResults: AlignmentResult[];
  selectedSampleIds: string[];
  selectedVariantIds: string[];
  filters: {...};
  loading: boolean;
  error: string | null;
}
```

---

## Dashboard 页面数据流

**文件**: [Dashboard.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx)

### 1. 用户交互 → 状态变更 → UI 重渲染路径

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户交互层                                │
├─────────────────────────────────────────────────────────────────┤
│  • 点击「新建分析」按钮 → navigate('/workbench')                │
│  • 点击统计卡片 → <Link> 路由跳转                                │
│  • 页面挂载 → useEffect 触发 fetchStats()                       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                        数据获取层                                │
├─────────────────────────────────────────────────────────────────┤
│  useEffect([analyses.length, samples.length, variants.length])  │
│       │                                                         │
│       ├─→ fetch('/api/stats/overview')                          │
│       │    ├─ 成功 → setStats(data.data)                        │
│       │    └─ 失败 → fallback: 使用本地数据计算 stats            │
│       │         { projects: {total:4, active:3,...}, ... }      │
│       └─→ finally: setLoading(false)                           │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     组件内派生计算 (每次渲染)                     │
├─────────────────────────────────────────────────────────────────┤
│  1. statCards = stats ? [...] : []                              │
│     - 将 stats 对象转换为卡片配置数组                             │
│     - 每个卡片包含 title/value/subtitle/icon/link               │
│                                                                 │
│  2. recentAnalyses = analyses.slice(0, 5)                       │
│     - 取 store 中 analyses 前5条                                 │
│     - O(k) 复杂度, k=5                                         │
│                                                                 │
│  3. activeProjects = projects.filter(p => p.status==='active')  │
│                     .slice(0, 4)                                │
│     - 筛选活跃项目并取前4条                                      │
│     - O(n) n=projects.length                                    │
│                                                                 │
│  4. 变异类型百分比 (JSX内联计算)                                 │
│     - (stats.variants.snp / stats.variants.total) * 100        │
│     - (stats.variants.indel / stats.variants.total) * 100      │
│     - (stats.variants.pathogenic / stats.variants.total) * 100 │
│                                                                 │
│  5. 进度条随机宽度                                              │
│     - Math.min(95, 30 + Math.random() * 50)                    │
│     - ⚠️ 每次渲染重新计算，导致UI抖动                             │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                           UI 渲染                               │
├─────────────────────────────────────────────────────────────────┤
│  loading=true → 骨架屏                                          │
│  loading=false →                                               │
│    ├─ 4个统计卡片（statCards.map）                               │
│    ├─ 运行中分析提示条（stats.analyses.running > 0）             │
│    ├─ 最近分析列表（recentAnalyses.map）                         │
│    ├─ 活跃项目列表（activeProjects.map，含随机进度条）            │
│    └─ 变异类型分布 + 快速操作                                     │
└─────────────────────────────────────────────────────────────────┘
```

### 2. 组件内派生数据清单

| 派生数据 | 位置 | 计算方式 | 重算触发条件 |
|---------|------|---------|------------|
| `statCards` | [L42-L79](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L42-L79) | stats 转换为卡片数组 | `stats` 变化 |
| `recentAnalyses` | [L81](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L81) | `analyses.slice(0, 5)` | `analyses` 引用变化 |
| `activeProjects` | [L82](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L82) | `projects.filter().slice()` | `projects` 引用变化 |
| SNP百分比 | [L235](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L235) | 内联算术运算 | 每次渲染 |
| Indel百分比 | [L245](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L245) | 内联算术运算 | 每次渲染 |
| 致病性百分比 | [L255](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L255) | 内联算术运算 | 每次渲染 |
| 项目进度条宽度 | [L212](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L212) | `Math.random()` | **每次渲染都变化** |

---

## AnalysisWorkbench 页面数据流

**文件**: [AnalysisWorkbench.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx)

### 1. 用户交互 → 状态变更 → UI 重渲染路径

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户交互层                                │
├─────────────────────────────────────────────────────────────────┤
│  输入类交互 (本地 useState):                                     │
│  • 输入分析名称 → setAnalysisName()                             │
│  • 输入描述 → setAnalysisDescription()                          │
│  • 选择项目 → setSelectedProjectId() → 清空selectedBatchId      │
│  • 选择批次 → setSelectedBatchId()                              │
│                                                                 │
│  步骤操作:                                                       │
│  • 点击工具卡片 → addStep(toolId)                               │
│  • 点击已有步骤 → setSelectedStepId() + setEditorMode()         │
│  • 修改参数 → updateStepParameter()                             │
│  • 删除步骤 → removeStep()                                      │
│  • 点击「预览结果」→ setEditorMode('result')                    │
│                                                                 │
│  样本选择:                                                       │
│  • 勾选样本 → setSelectedSampleIds() (store action)             │
│                                                                 │
│  全局操作:                                                       │
│  • 点击「运行分析」→ runAnalysis()                              │
│  • 点击「保存模板」→ saveAsTemplate()                           │
│  • 点击「重置」→ resetForm()                                    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
         ┌─────────────────┴─────────────────┐
         │                                   │
         ▼                                   ▼
┌──────────────────────┐         ┌──────────────────────────────┐
│   本地组件状态        │         │       Zustand Store          │
│  (useState)          │         │                              │
│  - analysisName      │         │  Actions:                    │
│  - analysisDesc      │         │  - createAnalysis()          │
│  - selectedProjectId │         │  - runAlignment()            │
│  - selectedBatchId   │         │  - completeAnalysis()        │
│  - steps[]           │         │  - setSelectedSampleIds()    │
│  - selectedStepId    │         │  - saveAnalysisTemplate()    │
│  - editorMode        │         │                              │
│  - selectedTool      │         │  State changes trigger       │
│  - showVersionHistory│         │  all subscribed components   │
└──────────┬───────────┘         └──────────────┬───────────────┘
           │                                    │
           └────────────────┬───────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                     组件内派生计算 (每次渲染)                     │
├─────────────────────────────────────────────────────────────────┤
│  1. availableSamples (L33-L37)                                  │
│     ├─ selectedBatchId → samples.filter(s => s.batchId)         │
│     ├─ selectedProjectId → samples.filter(s => s.projectId)     │
│     └─ 否则 → samples                                           │
│                                                                 │
│  2. filteredBatches (L172-L174)                                 │
│     └─ selectedProjectId → batches.filter(b => b.projectId)     │
│                                                                 │
│  3. selectedStep (L39)                                          │
│     └─ steps.find(s => s.id === selectedStepId)                 │
│                                                                 │
│  4. selectedToolConfig (L40)                                    │
│     └─ ALIGNMENT_TOOLS.find(t => t.id === selectedStep.toolId)  │
│                                                                 │
│  5. 步骤列表中 tool 查询 (L299)                                 │
│     └─ steps.map(step => ALIGNMENT_TOOLS.find(t => t.id))       │
│     ⚠️ 与 #4 重复查询                                           │
│                                                                 │
│  6. 命令行预览 (L470-L472)                                      │
│     └─ Object.entries(selectedStep.parameters).map()            │
│        → 拼接 CLI 参数字符串                                    │
│                                                                 │
│  7. runAnalysis 内的派生 (L83-L111):                            │
│     ├─ steps.map() 生成 AnalysisStep[]                         │
│     │  └─ 每次都调用 ALIGNMENT_TOOLS.find() x2                 │
│     └─ parametersSnapshot 构造                                  │
│                                                                 │
│  8. 进度百分比 (L527)                                           │
│     └─ (currentAnalysis.currentStep / steps.length) * 100      │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  runAnalysis 完整调用链                                          │
├─────────────────────────────────────────────────────────────────┤
│  1. 验证表单 → alert if invalid                                │
│  2. 构造 analysisData (含 steps 映射)                           │
│  3. await createAnalysis(analysisData)                          │
│     ├─ store: delay(400)                                        │
│     ├─ set({ analyses: [...analyses, newAnalysis] })            │
│     └─ return newAnalysis                                       │
│  4. for each step: await runAlignment(toolId, params, sampleIds)│
│     ├─ store: delay(1500)                                       │
│     ├─ generateAlignmentResult() x samples x 3                  │
│     └─ set({ alignmentResults: results })                       │
│  5. await completeAnalysis(id, mockResults)                     │
│     ├─ 构造 resultSummary (随机数)                              │
│     ├─ 更新步骤状态为 completed                                  │
│     ├─ 添加版本历史记录                                         │
│     └─ generateReport()                                        │
│  6. alert('分析完成！')                                          │
└─────────────────────────────────────────────────────────────────┘
```

### 2. 组件内派生数据清单

| 派生数据 | 位置 | 计算方式 | 重算触发条件 |
|---------|------|---------|------------|
| `availableSamples` | [L33-L37](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L33-L37) | 条件过滤 samples | `selectedBatchId`, `selectedProjectId`, `samples` |
| `filteredBatches` | [L172-L174](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L172-L174) | 按项目过滤 batches | `selectedProjectId`, `batches` |
| `selectedStep` | [L39](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L39) | `steps.find()` | `steps`, `selectedStepId` |
| `selectedToolConfig` | [L40](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L40) | `ALIGNMENT_TOOLS.find()` | `selectedStep` |
| 步骤卡片 tool | [L299](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L299) | `ALIGNMENT_TOOLS.find()` 每个步骤调用 | `steps` |
| CLI命令行 | [L470-L472](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L470-L472) | `Object.entries().map().join()` | `selectedStep` |
| AnalysisStep[] | [L91-L103](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L91-L103) | steps 映射含双重 find | runAnalysis 调用时 |
| 进度百分比 | [L527](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/AnalysisWorkbench.tsx#L527) | 内联算术运算 | `currentAnalysis` |

---

## VariantComparison 页面数据流

**文件**: [VariantComparison.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx)

### 1. 用户交互 → 状态变更 → UI 重渲染路径

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户交互层                                │
├─────────────────────────────────────────────────────────────────┤
│  筛选条件:                                                       │
│  • 选择项目 → setSelectedProjectId() → 清空批次和样本选择        │
│  • 选择批次 → setSelectedBatchId() → 清空样本选择                │
│  • 输入搜索词 → setSearchText()                                 │
│  • 选择类型/影响/临床筛选 → setFilterXxx()                      │
│  • 勾选「仅共有」→ setShowSharedOnly() + 互斥showUniqueOnly     │
│  • 勾选「仅特有」→ setShowUniqueOnly() + 互斥showSharedOnly     │
│  • 切换筛选面板 → setShowFilters()                              │
│                                                                 │
│  样本选择:                                                       │
│  • 勾选样本 → setSelectedSampleIds() (store action)             │
│  • 移除已选样本 → setSelectedSampleIds(filter)                  │
│                                                                 │
│  结果操作:                                                       │
│  • 点击变异行 → setSelectedVariant() 打开详情弹窗               │
│  • 点击眼睛图标 → 同上                                          │
│  • 点击「导出结果」→ handleExportResults() → CSV下载            │
│  • 弹窗内「导出详情」→ handleExportVariantDetail() → JSON下载   │
│  • 关闭弹窗 → setSelectedVariant(null)                          │
└──────────────────────────┬──────────────────────────────────────┘
                           │
         ┌─────────────────┴─────────────────┐
         │                                   │
         ▼                                   ▼
┌──────────────────────┐         ┌──────────────────────────────┐
│   本地组件状态        │         │       Zustand Store          │
│  (useState)          │         │                              │
│  - selectedProjectId │         │  - selectedSampleIds         │
│  - selectedBatchId   │         │  - samples                   │
│  - searchText        │         │  - variants                  │
│  - filterType        │         │  - projects                  │
│  - filterEffect      │         │  - batches                   │
│  - filterClinical    │         │                              │
│  - showSharedOnly    │         │  setSelectedSampleIds()      │
│  - showUniqueOnly    │         │  变更触发重渲染               │
│  - selectedVariant   │         │                              │
│  - showFilters       │         │                              │
│  - comparisonResults │         │                              │
│  - loading           │         │                              │
└──────────┬───────────┘         └──────────────┬───────────────┘
           │                                    │
           └────────────────┬───────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                   useEffect: 比对数据获取                        │
│              依赖: [selectedSampleIds, variants]                │
├─────────────────────────────────────────────────────────────────┤
│  if selectedSampleIds.length < 2:                               │
│     setComparisonResults([]); return;                           │
│                                                                 │
│  setLoading(true)                                               │
│  try:                                                           │
│    fetch('/api/variants/compare?sampleIds=...')                 │
│    → setComparisonResults(data.data.items)                      │
│  catch (error):                                                 │
│    ═══════════════════════════════════════════                  │
│    FALLBACK: 本地计算                                           │
│    ═══════════════════════════════════════════                  │
│    1. 构建 variantMap: Map<key, {variant, samples[]}>          │
│    2. selectedSampleIds.forEach(sampleId =>                    │
│         variants.filter(v => v.sampleId === sampleId)          │
│           .forEach(v => variantMap 聚合)                       │
│       )                                                         │
│    3. Array.from(variantMap.entries()).map() 构造结果           │
│       - key, variant, sharedBy, sampleCount                    │
│       - isShared = samples.length === selectedSampleIds.length │
│       - isUnique = samples.length === 1                        │
│    setComparisonResults(results)                               │
│  finally: setLoading(false)                                    │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     组件内派生计算 (每次渲染)                     │
├─────────────────────────────────────────────────────────────────┤
│  1. availableSamples (L60-L64)                                  │
│     └─ 同 AnalysisWorkbench 逻辑                                │
│                                                                 │
│  2. filteredBatches (L66-L68)                                   │
│     └─ 同 AnalysisWorkbench 逻辑                                │
│                                                                 │
│  3. filteredResults (L119-L136)  ⚠️ 关键复杂派生                │
│     comparisonResults.filter(result => {                        │
│       ├─ 搜索: gene/chromosome/position/proteinChange          │
│       ├─ filterType: v.type !== filterType → false             │
│       ├─ filterEffect: v.effect !== filterEffect → false       │
│       ├─ filterClinical: 临床意义筛选                           │
│       ├─ showSharedOnly: !isShared → false                     │
│       └─ showUniqueOnly: !isUnique → false                     │
│     })                                                          │
│     O(m) m=comparisonResults.length                             │
│                                                                 │
│  4. getSampleName (L138)                                        │
│     samples.find(s => s.id === sampleId)?.name                 │
│     ⚠️ 每次调用都是 O(n) 查找                                   │
│                                                                 │
│  5. stats (L140-L145)                                           │
│     {                                                           │
│       total: comparisonResults.length,                          │
│       shared: comparisonResults.filter(r => r.isShared).length, │
│       unique: comparisonResults.filter(r => r.isUnique).length, │
│       pathogenic: comparisonResults                            │
│         .filter(r => r.variant.clinicalSignificance             │
│           === 'pathogenic').length                              │
│     }                                                           │
│     ⚠️ 3次 filter 遍历，O(m)*3                                  │
│                                                                 │
│  6. 样本列表变异计数 (L282)                                     │
│     variants.filter(v => v.sampleId === sample.id).length      │
│     ⚠️ 每个样本都 O(k) 过滤，可用 Map 预计算                     │
│                                                                 │
│  7. 百分比/格式化 (JSX内联):                                    │
│     - variant.quality.toFixed(0)                               │
│     - (variant.alleleFrequency * 100).toFixed(1)               │
│     - variant.position.toLocaleString()                        │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                           UI 渲染                               │
├─────────────────────────────────────────────────────────────────┤
│  selectedSampleIds.length < 2 → 提示选择样本                    │
│  loading → 加载动画                                             │
│  否则:                                                          │
│    ├─ 4个统计数字卡片（stats）                                   │
│    ├─ 左侧面板: 项目/批次选择 + 样本列表 + 已选样本              │
│    └─ 右侧面板:                                                 │
│       ├─ 搜索栏 + 筛选器                                        │
│       └─ 表格（filteredResults.map）:                          │
│           - 每行展示基因/位置/变化/类型/影响等                   │
│           - 点击行打开 VariantDetailModal                      │
│                                                                 │
│  selectedVariant → 模态弹窗展示详情                              │
└─────────────────────────────────────────────────────────────────┘
```

### 2. 组件内派生数据清单

| 派生数据 | 位置 | 计算方式 | 重算触发条件 | 复杂度 |
|---------|------|---------|------------|--------|
| `availableSamples` | [L60-L64](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L60-L64) | 条件过滤 samples | project/batch/samples | O(n) |
| `filteredBatches` | [L66-L68](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L66-L68) | 按项目过滤 batches | project/batches | O(n) |
| `comparisonResults` | useEffect fallback | 双重循环+Map聚合 | selectedSamples/variants | O(s*v) |
| `filteredResults` | [L119-L136](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L119-L136) | 多条件 filter | 任何筛选/搜索条件变化 | O(m) |
| `stats` | [L140-L145](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L140-L145) | 3次filter计数 | comparisonResults | O(m)*3 |
| `getSampleName()` | [L138](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L138) | `samples.find()` | 每次调用 | O(n) |
| 样本变异数 | [L282](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L282) | `variants.filter().length` | variants | 每个样本O(k) |

---

## 派生数据计算清单

### 按组件分类汇总

#### 全局 Store 内派生
| 位置 | 派生数据 | 说明 |
|-----|---------|------|
| [useAnalysisStore.ts L75-L91](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L75-L91) | `initAnalysisWithHistory` | 确保 analysis 有 versionHistory，初始化时执行一次 |
| [useAnalysisStore.ts L65-L73](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L65-L73) | `computeFileHash` | 报告生成时计算样本文件哈希，简单哈希算法 |
| [useAnalysisStore.ts L353-L359](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L353-L359) | `inputFileHashes` | generateReport 内循环计算 |
| [useAnalysisStore.ts L361-L369](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L361-L369) | `variantSummary` | generateReport 内多重 filter 统计 |
| [useAnalysisStore.ts L371-L383](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L371-L383) | `sampleTableData` | generateReport 内 map+filter |
| [useAnalysisStore.ts L385-L389](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L385-L389) | `variantTypeData` | generateReport 内分类统计 |

#### 跨页面重复逻辑
| 派生逻辑 | Dashboard | AnalysisWorkbench | VariantComparison |
|---------|-----------|-------------------|-------------------|
| availableSamples (按project/batch过滤) | ❌ | ✅ L33 | ✅ L60 |
| filteredBatches (按project过滤) | ❌ | ✅ L172 | ✅ L66 |
| ALIGNMENT_TOOLS.find() | ❌ | ✅ L40, L43, L93, L95, L299, L392 | ❌ |
| samples.find() 名称查找 | ❌ | ❌ | ✅ L138 (getSampleName) |

---

## 重复计算识别与优化建议

### 🔴 高优先级问题

| # | 问题描述 | 位置 | 影响 | 优化方案 |
|---|---------|------|------|---------|
| 1 | **进度条使用 Math.random()** | [Dashboard.tsx L212](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L212) | 每次渲染宽度变化，UI闪烁；应是确定性值 | 使用 `useMemo` 或基于 project 数据计算稳定值，或移到 store |
| 2 | **stats 统计 3次 filter 遍历** | [VariantComparison.tsx L141-L144](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L141-L144) | 3次独立遍历 O(m)*3，数据量大时性能下降 | 单次 reduce 同时计算 4 个统计值 |
| 3 | **样本列表中每个样本都 filter variants** | [VariantComparison.tsx L282](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L282) | 渲染样本列表时 O(n_samples * n_variants) | 预处理 `variantCountBySampleId: Map<string, number>` 用 useMemo |
| 4 | **getSampleName 每次调用 find()** | [VariantComparison.tsx L138](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L138) | 在 map 循环中每次 O(n) 查找 | 创建 `sampleNameMap = useMemo(() => new Map(samples.map(s => [s.id, s.name])), [samples])` |

### 🟡 中优先级问题

| # | 问题描述 | 位置 | 影响 | 优化方案 |
|---|---------|------|------|---------|
| 5 | **ALIGNMENT_TOOLS.find() 重复调用** | AnalysisWorkbench 多处 | L40(selectedToolConfig)和L299(步骤卡片)重复查询；runAnalysis中L93/L95双重find | 构建 toolMap `useMemo(() => new Map(ALIGNMENT_TOOLS.map(t => [t.id, t])), [])` O(1)查找 |
| 6 | **派生数据未使用 useMemo** | 全部三个页面 | 所有派生数据每次渲染都重算，即使依赖未变 | 将纯派生计算用 `useMemo` 包裹，明确依赖数组 |
| 7 | **availableSamples/filteredBatches 重复** | Workbench和Comparison页面 | 同样的过滤逻辑写了两遍 | 提取为自定义 hook: `useFilteredSamples(projectId, batchId)` |
| 8 | **变异类型百分比内联计算** | Dashboard.tsx L235,L245,L255 | 每次渲染重算 | useMemo 或在 API 层直接返回百分比 |
| 9 | **filteredResults 过滤链** | VariantComparison.tsx L119-136 | 所有筛选条件变化都重新遍历全量数据 | 考虑使用 useMemo；数据量大时考虑记忆化或 Web Worker |

### 🟢 低优先级 / 架构优化

| # | 建议 | 说明 |
|---|------|------|
| 10 | **考虑使用 selectors** | Zustand 的 selector 可避免组件因无关状态变化而重渲染。例如 Dashboard 只需要 stats 相关数据，不需要 alignmentResults 等 |
| 11 | **将聚合统计移到 Store 或 API** | variantSummary、sampleTableData 等统计逻辑现在散落在组件和 store 的 report 生成中，可集中到 API 层 |
| 12 | **命令行预览防抖** | AnalysisWorkbench 中参数输入时实时拼接 CLI 字符串，频繁输入时可考虑防抖 |
| 13 | **DNA 序列渲染性能** | AlignmentResultCard 中 split('').map() 逐个碱基渲染，长序列时 DOM 节点过多，可考虑分段渲染或虚拟滚动 |

### 代码优化示例：stats 单次遍历
```typescript
// Before: 3次filter
const stats = {
  total: comparisonResults.length,
  shared: comparisonResults.filter(r => r.isShared).length,
  unique: comparisonResults.filter(r => r.isUnique).length,
  pathogenic: comparisonResults.filter(r => r.variant.clinicalSignificance === 'pathogenic').length,
};

// After: 单次reduce
const stats = useMemo(() => {
  return comparisonResults.reduce((acc, r) => {
    if (r.isShared) acc.shared++;
    if (r.isUnique) acc.unique++;
    if (r.variant.clinicalSignificance === 'pathogenic') acc.pathogenic++;
    return acc;
  }, { total: comparisonResults.length, shared: 0, unique: 0, pathogenic: 0 });
}, [comparisonResults]);
```

### 代码优化示例：sampleNameMap
```typescript
const sampleNameMap = useMemo(() => {
  const map = new Map<string, string>();
  samples.forEach(s => map.set(s.id, s.name));
  return map;
}, [samples]);

const getSampleName = (sampleId: string) => sampleNameMap.get(sampleId) || sampleId;
```

---

## API Fallback 接入点

### 当前 Fallback 现状
项目已实现**渐进式降级**策略：API 请求失败时自动使用本地 mock 数据计算。以下是所有 fallback 点的详细分析：

### 1. Dashboard - 统计概览 Fallback

**位置**: [Dashboard.tsx L20-L40](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41/tl-41-618_Earth/src/pages/Dashboard.tsx#L20-L40)

```
API端点: GET /api/stats/overview
├─ 成功路径 → setStats(data.data) 使用后端聚合数据
└─ 失败路径 (catch) → 本地 fallback 计算
   ├─ projects: 硬编码 {total:4, active:3, completed:1}
   ├─ samples: {total: samples.length, byProject: []}
   ├─ analyses: {total: analyses.length, completed:3, running:1, ...}
   │            ⚠️ 注意: completed/running 等是硬编码而非从 store 统计
   └─ variants: {total: variants.length, pathogenic:12, snp:60, indel:20}
                ⚠️ 注意: pathogenic/snp/indel 是硬编码
```

**后端实现**: [api/index.ts L427-L457](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/api/index.ts#L427-L457)
- 正确从 MOCK 数据计算各种统计值
- **fallback 不一致问题**: 后端正确计算，但前端 fallback 部分字段硬编码

**改进建议**: Fallback 也应从 store 数据实时计算，而非硬编码数字：
```typescript
catch (error) {
  setStats({
    projects: {
      total: projects.length,
      active: projects.filter(p => p.status === 'active').length,
      completed: projects.filter(p => p.status === 'completed').length,
    },
    samples: { total: samples.length, byProject: [] },
    analyses: {
      total: analyses.length,
      completed: analyses.filter(a => a.status === 'completed').length,
      running: analyses.filter(a => a.status === 'running').length,
      pending: analyses.filter(a => a.status === 'pending').length,
      failed: analyses.filter(a => a.status === 'failed').length,
    },
    variants: {
      total: variants.length,
      pathogenic: variants.filter(v => v.clinicalSignificance === 'pathogenic').length,
      snp: variants.filter(v => v.type === 'SNP').length,
      indel: variants.filter(v => ['INDEL','INSERTION','DELETION'].includes(v.type)).length,
    },
  });
}
```

---

### 2. VariantComparison - 变异比对 Fallback

**位置**: [VariantComparison.tsx L70-L117](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/pages/VariantComparison.tsx#L70-L117)

```
API端点: GET /api/variants/compare?sampleIds=id1,id2,...
├─ 成功路径 → setComparisonResults(data.data.items)
└─ 失败路径 (catch) → 本地 fallback 完整比对算法
   ├─ 1. 创建 variantMap = new Map()
   ├─ 2. 遍历每个选中样本的 variants:
   │     for sampleId of selectedSampleIds:
   │       variants.filter(v => v.sampleId === sampleId)
   │         .forEach(v => 按键 chr-pos-ref-alt 聚合)
   └─ 3. Map → ComparisonResult[] 数组
        - sharedBy, sampleCount
        - isShared: 所有选中样本都有
        - isUnique: 仅一个样本有
```

**后端实现**: [api/index.ts L213-L251](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/api/index.ts#L213-L251)
- ⚠️ **前后端逻辑重复**: fallback 算法与后端实现**完全一致**，代码重复
- 后端还额外做了分页处理 (paginate)，前端 fallback 没有分页

**改进建议**: 将比对核心逻辑提取到 shared 层，前后端共用：
```typescript
// shared/variantComparison.ts
export function compareVariants(
  allVariants: Variant[],
  selectedSampleIds: string[]
): ComparisonResult[] {
  // 核心比对逻辑，前后端共用
}
```

---

### 3. AnalysisWorkbench - 比对执行 (Store层)

**位置**: [useAnalysisStore.ts L174-L187](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L174-L187)

```
API端点: POST /api/align
         Body: { toolId, parameters, sampleIds }
┌─────────────────────────────────────────────────────────────┐
│  ⚠️ 注意: 当前 runAlignment action 直接本地mock，           │
│     没有真正调用 API！这不是try-catch fallback，            │
│     而是硬编码在 store 中                                    │
└─────────────────────────────────────────────────────────────┘

当前实现:
  set({ loading: true })
  delay(1500)
  results = sampleIds.flatMap(sampleId =>
    Array.from({length:3}, (_,i) =>
      generateAlignmentResult(sampleId, `subject_${i+1}`)
    )
  )
  set({ alignmentResults: results, loading: false })
```

**后端实现**: [api/index.ts L273-L289](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/api/index.ts#L273-L289)
- 后端接口已实现，但前端 store 没有调用

**改进建议 (API-first + fallback)**:
```typescript
runAlignment: async (toolId, params, sampleIds) => {
  set({ loading: true, error: null });
  let results: AlignmentResult[];
  try {
    const res = await fetch('/api/align', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ toolId, parameters: params, sampleIds }),
    });
    const data = await res.json();
    if (data.success) {
      results = data.data;
    } else {
      throw new Error(data.message);
    }
  } catch (error) {
    // Fallback: 本地生成
    results = sampleIds.flatMap(sampleId =>
      Array.from({ length: 3 }, (_, i) =>
        generateAlignmentResult(sampleId, `subject_${i + 1}`)
      )
    );
  }
  set({ alignmentResults: results, loading: false });
},
```

---

### 4. 其他 Store Actions 全部使用本地 Mock

以下 actions 当前**完全没有调用 API**，直接操作内存中的 mock 数据：

| Action | 位置 | 对应后端API | 建议接入方式 |
|--------|------|------------|------------|
| `fetchProjects` | [L121-L125](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L121-L125) | `GET /api/projects` | API优先，失败返回 MOCK_PROJECTS |
| `fetchBatches` | [L127-L134](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L127-L134) | `GET /api/batches` | 同上 |
| `fetchSamples` | [L136-L143](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L136-L143) | `GET /api/samples` | 同上 |
| `fetchAnalyses` | [L145-L152](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L145-L152) | `GET /api/analyses` | 同上 |
| `fetchVariants` | [L154-L163](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L154-L163) | `GET /api/variants` | 同上 |
| `fetchReports` | [L165-L172](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L165-L172) | `GET /api/reports` | 同上 |
| `createAnalysis` | [L253-L292](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L253-L292) | `POST /api/analyses` | API优先，失败本地创建 |
| `updateAnalysis` | [L294-L334](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L294-L334) | `PUT /api/analyses/:id` | 同上 |
| `generateReport` | [L336-L446](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L336-L446) | `POST /api/reports` | API优先，失败本地生成（注意：后端 generateReport 也用同样mock算法） |
| `createProject` | [L448-L471](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L448-L471) | `POST /api/projects` | API优先 |
| `createSample` | [L473-L499](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Earth/src/store/useAnalysisStore.ts#L473-L499) | (无后端) | 可扩展后端 |

### Fallback 接入点通用模式

所有 API 调用应遵循统一模式：

```typescript
// 统一API服务封装
async function apiCall<T>(
  url: string,
  options?: RequestInit,
  fallbackData?: T
): Promise<T> {
  try {
    const res = await fetch(url, {
      headers: { 'Content-Type': 'application/json' },
      ...options,
    });
    const data = await res.json();
    if (data.success) return data.data;
    throw new Error(data.message || 'API Error');
  } catch (error) {
    console.warn(`API call failed: ${url}, using fallback data`, error);
    if (fallbackData !== undefined) return fallbackData;
    throw error;
  }
}
```

### Fallback 策略总结图

```
                        ┌─────────────────┐
                        │   组件/User     │
                        └────────┬────────┘
                                 │
                                 ▼
                        ┌─────────────────┐
                        │  Zustand Store  │
                        └────────┬────────┘
                                 │
           ┌─────────────────────┼─────────────────────┐
           │                     │                     │
           ▼                     ▼                     ▼
   ┌───────────────┐    ┌───────────────┐    ┌───────────────┐
   │ GET /api/...  │    │ POST /api/... │    │ PUT /api/...  │
   └───────┬───────┘    └───────┬───────┘    └───────┬───────┘
           │                     │                     │
     ┌─────┴─────┐         ┌─────┴─────┐         ┌─────┴─────┐
     │  Success  │         │  Success  │         │  Success  │
     │ → Update  │         │ → Update  │         │ → Update  │
     │   Store   │         │   Store   │         │   Store   │
     └─────┬─────┘         └─────┬─────┘         └─────┬─────┘
           │                     │                     │
           └─────────────────────┼─────────────────────┘
                                 │
                           Failure│
                                 ▼
                        ┌─────────────────┐
                        │  Catch Block    │
                        │  Fallback Mode  │
                        └────────┬────────┘
                                 │
           ┌─────────────────────┼─────────────────────┐
           │                     │                     │
           ▼                     ▼                     ▼
   ┌───────────────┐    ┌───────────────┐    ┌───────────────┐
   │ Return cached │    │ Local compute │    │  Persist to   │
   │ MOCK data     │    │ algorithm     │    │ localStorage  │
   └───────────────┘    └───────────────┘    └───────────────┘
```

---

## 总结

### 数据流优化优先级
1. **立即修复**: Math.random 进度条问题、fallback 硬编码值与 store 数据不一致
2. **性能优化**: useMemo 包裹派生数据、预处理 Map 避免 O(n) 循环内 find/filter
3. **代码复用**: availableSamples/filteredBatches 提取 hook、ALIGNMENT_TOOLS 查找使用 Map
4. **架构改进**: 
   - 提取共享的 variant comparison 核心算法到 shared/ 避免前后端重复
   - Store 中 fetch*/create* 等 actions 改为 API 优先 + fallback 模式，当前全是硬编码 mock
   - 统一封装 API 调用层，标准化 fallback 策略
