# 页面数据流与派生计算分析

> 分析对象：`Dashboard`、`AnalysisWorkbench`、`VariantComparison` 三个核心页面
> 分析维度：用户交互 → 状态变更 → UI 重渲染的完整路径，识别组件内派生数据、重复计算、以及 API fallback 接入点
> 状态层：[useAnalysisStore.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts)（Zustand 单一全局 store）
> 数据源：`@shared/mockData`（前端兜底）+ `/api/*`（Express，[api/index.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts)）

---

## 一、Dashboard 页面

文件：[Dashboard.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx)

### 1.1 数据流路径

```
[挂载] useEffect ─────────────────────────────────┐
   │                                              │
   ├─ fetch('/api/stats/overview')                │
   │   ├─ 成功 → setStats(data.data)              │
   │   └─ 失败 → setStats({...本地兜底})  ◀── fallback 1
   │                                              │
[全局 store] useAnalysisStore                     │
   │   projects / analyses / samples / variants   │
   │           │                                  │
[组件内派生]   ▼                                  │
   ├─ statCards   (依赖 stats)                    │
   ├─ recentAnalyses = analyses.slice(0, 5)       │
   ├─ activeProjects = projects.filter(...).slice(0,4)
   │                                              │
[渲染] JSX ◀──────────────────────────────────────┘
   │
[交互] 卡片/链接点击 → react-router navigate
   │
[副作用] analyses.length / samples.length / variants.length 变化
        → useEffect 依赖触发 → 重新拉取 stats（即使 store 已有数据）
```

### 1.2 组件内派生数据

| 派生项 | 计算位置 | 依赖 | 是否需要 memo |
|---|---|---|---|
| `statCards` | [Dashboard.tsx:42-79](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx#L42-L79) | `stats` | 否（仅取属性） |
| `recentAnalyses` | [Dashboard.tsx:81](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx#L81) | `analyses` | 是（每次渲染重切片） |
| `activeProjects` | [Dashboard.tsx:82](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx#L82) | `projects` | 是（filter+slice 重复执行） |
| 进度条宽度 `30 + Math.random()*50` | [Dashboard.tsx:212](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx#L212) | 无 | **严重问题**：每次渲染随机变化，非纯函数 |
| 变异占比 `(snp/total)*100` 等 | [Dashboard.tsx:235/245/255](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx#L235-L255) | `stats.variants` | 是（重复计算 3 次） |

### 1.3 API fallback 接入点

- `GET /api/stats/overview` → [api/index.ts:427-457](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts#L427-L457)
- 失败兜底见 [Dashboard.tsx:28-37](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx#L28-L37)：兜底数据混合了 `samples.length / analyses.length / variants.length`（真实 store 长度）与硬编码（`pathogenic: 12, snp: 60, indel: 20`），与服务端真实统计口径不一致。

---

## 二、AnalysisWorkbench 页面

文件：[AnalysisWorkbench.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx)

### 2.1 数据流路径

```
[全局 store] samples, projects, batches, analyses, alignmentResults,
             selectedSampleIds, currentAnalysis, loading, error
   │
[本地 state] analysisName, analysisDescription, selectedProjectId,
             selectedBatchId, steps[], selectedStepId, editorMode,
             selectedTool, showVersionHistory
   │
[派生]
   ├─ availableSamples   ← 由 selectedBatchId / selectedProjectId 过滤 samples
   ├─ filteredBatches    ← 由 selectedProjectId 过滤 batches
   ├─ selectedStep       ← steps.find(...)
   ├─ selectedToolConfig ← ALIGNMENT_TOOLS.find(...)
   │
[交互] addStep / updateStepParameter / removeStep / runAnalysis / saveAsTemplate / resetForm
   │       │
   │       └─ runAnalysis:
   │            createAnalysis  → store
   │            for step in steps: runAlignment → store(alignmentResults)
   │            completeAnalysis → store + 自动 generateReport
   │
[渲染] 三栏：基本信息 / 步骤列表 / 编辑器 (select|configure|result)
```

### 2.2 组件内派生数据

| 派生项 | 计算位置 | 依赖 | 重复计算情况 |
|---|---|---|---|
| `availableSamples` | [AnalysisWorkbench.tsx:33-37](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L33-L37) | samples / 选择项 | 每次渲染重新 filter，**未 memo** |
| `filteredBatches` | [AnalysisWorkbench.tsx:172-174](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L172-L174) | batches / projectId | 同上 |
| `selectedStep` | [AnalysisWorkbench.tsx:39](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L39) | steps / selectedStepId | find 每次重跑 |
| `selectedToolConfig` | [AnalysisWorkbench.tsx:40](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L40) | selectedStep | 同上 |
| 步骤行内 `tool = ALIGNMENT_TOOLS.find(t => t.id === step.toolId)` | [AnalysisWorkbench.tsx:299](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L299) | step | **重复计算**：在列表 map、`runAnalysis` 拼装步骤时 [L93/L95](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L91-L96) 又分别执行了两次 find |
| 命令行预览字符串 | [AnalysisWorkbench.tsx:470-473](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L470-L473) | selectedStep.parameters | 每次渲染拼接，可 memo |
| 进度条百分比 `currentStep / steps.length * 100` | [AnalysisWorkbench.tsx:527](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L527) | currentAnalysis | 简单运算可保留 |
| `runAnalysis` 中 `totalVars / snpCount / indelCount / pathogenicCount` | [AnalysisWorkbench.tsx:120-129](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/AnalysisWorkbench.tsx#L120-L129) | 随机数 | **与 store.completeAnalysis 中相同公式重复**（[useAnalysisStore.ts:199-208](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L199-L208)） |

### 2.3 API fallback 接入点

页面本身**没有直接 fetch**，全部走 store action：

| 调用点 | store action | 后端真实 API（已存在）|
|---|---|---|
| `createAnalysis` | [useAnalysisStore.ts:253-292](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L253-L292) | `POST /api/analyses` ([api/index.ts:169](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts#L169)) — **未接入** |
| `runAlignment` | [useAnalysisStore.ts:174-187](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L174-L187) | `POST /api/align` ([api/index.ts:273](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts#L273)) — **未接入** |
| `completeAnalysis` | [useAnalysisStore.ts:189-251](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L189-L251) | `PUT /api/analyses/:id` ([api/index.ts:185](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts#L185)) — **未接入** |
| `saveAnalysisTemplate` | [useAnalysisStore.ts:565-583](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L565-L583) | 直接写 `localStorage` —无后端 |

> 当前所有 store action 走的是 mock 内存数据 + `delay()`，并未先尝试 fetch。此处为 **fallback 注入点**：可在 action 内部先 `try { fetch(...) } catch { /* mock 流程 */ }`，模式与 Dashboard / VariantComparison 保持一致。

---

## 三、VariantComparison 页面

文件：[VariantComparison.tsx](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx)

### 3.1 数据流路径

```
[全局 store] samples, variants, projects, batches, selectedSampleIds
   │
[本地 state] selectedProjectId, selectedBatchId, searchText, filterType,
             filterEffect, filterClinical, showSharedOnly, showUniqueOnly,
             selectedVariant, showFilters, comparisonResults, loading
   │
[派生]
   ├─ availableSamples   ← samples 按项目/批次过滤
   ├─ filteredBatches    ← batches 按项目过滤
   │
[副作用] useEffect([selectedSampleIds, variants])
   │   if (selectedSampleIds.length < 2)  setComparisonResults([])
   │   else fetch('/api/variants/compare?sampleIds=...')
   │           ├─ 成功 → setComparisonResults(data.data.items)
   │           └─ 失败 → 在组件内重新做一次 variantMap 聚合 ◀── fallback 2
   │
[派生-2]
   ├─ filteredResults   ← comparisonResults 二次过滤(搜索/类型/影响/临床/共享/特有)
   ├─ stats             ← {total, shared, unique, pathogenic} 4 次 filter
   ├─ getSampleName(id) ← 每行调用一次 samples.find
   │
[交互] 选样本 / 切换过滤 / 点击行 → setSelectedVariant(modal)
```

### 3.2 组件内派生数据

| 派生项 | 计算位置 | 重复 / 性能问题 |
|---|---|---|
| `availableSamples` | [VariantComparison.tsx:60-64](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L60-L64) | 每次渲染重 filter |
| `filteredBatches` | [VariantComparison.tsx:66-68](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L66-L68) | 同上 |
| 左侧每个样本"X 变异" `variants.filter(v => v.sampleId === sample.id).length` | [VariantComparison.tsx:282](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L282) | **严重**：列表每行都对全量 `variants` 走一遍 filter，O(n_samples × n_variants) |
| `comparisonResults`（兜底分支） | [VariantComparison.tsx:87-110](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L87-L110) | 与后端 [api/index.ts:224-247](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts#L224-L247) **同一聚合逻辑被重复实现两次** |
| `filteredResults` | [VariantComparison.tsx:119-136](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L119-L136) | 每次输入框击键全量 filter，未 memo / 未防抖 |
| `stats` | [VariantComparison.tsx:140-145](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L140-L145) | 对 `comparisonResults` 连续 3 次 filter，可单次 reduce |
| `getSampleName` | [VariantComparison.tsx:138](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L138) | 每次行渲染对 samples 做 find；可改为 `Map<id, name>` |

### 3.3 API fallback 接入点

- `GET /api/variants/compare?sampleIds=...` → [api/index.ts:213-251](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts#L213-L251)
- 失败兜底：[VariantComparison.tsx:86-110](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L86-L110) 重做一次 variantMap 聚合（与后端逻辑一致，可抽到 `@shared` 复用）。
- 注意：useEffect 依赖里还有完整的 `variants` 引用，store 中任意 `set({ variants })` 都会触发再次拉取（[VariantComparison.tsx:117](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L117)）。

---

## 四、可优化的派生计算清单（汇总）

| 优先级 | 页面 | 派生项 | 当前问题 | 建议方案 |
|---|---|---|---|---|
| ⭐⭐⭐ | Dashboard | 进度条 `Math.random()` | 每次渲染随机变化，非确定 UI | 用 `project.progress` 字段或在 store 初始化时一次性生成 |
| ⭐⭐⭐ | VariantComparison | 左侧"X 变异"`variants.filter()` | O(samples × variants) 每次渲染 | 在 store 或 selector 中预聚合 `Map<sampleId, count>` |
| ⭐⭐⭐ | VariantComparison | 兜底聚合 vs 后端聚合 | 两份 variantMap 实现，逻辑漂移风险 | 抽到 `@shared/utils/compareVariants.ts` |
| ⭐⭐⭐ | Workbench | `runAnalysis` 中 totalVars/snp/indel/path | 与 `completeAnalysis` 重复 | 仅由 store 计算，组件只传输入 |
| ⭐⭐ | Workbench | `ALIGNMENT_TOOLS.find` | 多处重复 find | 构造 `TOOL_MAP = new Map(...)` 工具表 |
| ⭐⭐ | VariantComparison | `getSampleName` | 行级 find | `useMemo(() => new Map(samples.map(s=>[s.id,s.name])))` |
| ⭐⭐ | VariantComparison | `stats` 4 次 filter | 三次链式 filter | 单次 `reduce` 同时累加 |
| ⭐⭐ | Dashboard | `recentAnalyses` / `activeProjects` | filter+slice 每次渲染 | useMemo 或在 store selector 中暴露 |
| ⭐⭐ | Workbench / VC | `availableSamples` / `filteredBatches` | 重复 filter | useMemo with [deps] |
| ⭐ | Dashboard | 变异占比百分比 | 三个相似计算 | 提前算成数组 |
| ⭐ | Workbench | 命令行预览拼接 | 每渲染拼一次 | useMemo |
| ⭐ | Workbench | `selectedStep` / `selectedToolConfig` find | 多次渲染 find | useMemo 或保存 toolId→config Map |
| ⭐ | 全局 | store action 命名一致性 | filter 后 set 会污染原始数据 | fetchXxx 应保留全集，过滤交给 selector |

---

## 五、API Fallback 接入点（汇总）

后端已实现的接口：[api/index.ts](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts)

| 端点 | 调用方 | 当前接入 | 兜底位置 |
|---|---|---|---|
| `GET /api/stats/overview` | Dashboard 直接 fetch | ✅ 已接入 | [Dashboard.tsx:28-37](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/Dashboard.tsx#L28-L37)（mock 字段拼装） |
| `GET /api/variants/compare` | VariantComparison 直接 fetch | ✅ 已接入 | [VariantComparison.tsx:86-110](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/pages/VariantComparison.tsx#L86-L110)（重做聚合） |
| `POST /api/analyses` | Workbench → `createAnalysis` | ❌ 未接入 | 需在 [useAnalysisStore.ts:253](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L253) try fetch / catch 走当前 mock |
| `PUT /api/analyses/:id` | Workbench → `updateAnalysis` / `completeAnalysis` | ❌ 未接入 | [useAnalysisStore.ts:189/294](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L189) |
| `POST /api/align` | Workbench → `runAlignment` | ❌ 未接入 | [useAnalysisStore.ts:174](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L174) |
| `POST /api/reports` | Workbench → `generateReport` | ❌ 未接入（前端重写一次） | [useAnalysisStore.ts:336-446](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/src/store/useAnalysisStore.ts#L336-L446) 与 [api/index.ts:309-425](file:///Users/tog/Desktop/code/gsb/gsb-617/tl-41/tl-41-618_Mercury/api/index.ts#L309-L425) **重复**整套 commandLines/inputFileHashes/sampleTableData/variantTypeData |
| `GET /api/analyses` `GET /api/projects` `GET /api/batches` `GET /api/samples` `GET /api/variants` | store fetchXxx | ❌ 未接入（直接读 MOCK） | 各 fetchXxx action |

> 推荐统一封装：新增 `src/api/client.ts`，提供 `safeFetch<T>(url, fallback: () => T)`；store action 与页面级 fetch 都走它，达到「在线优先 + 离线降级」一致体验。

---

## 六、关键观察与重构建议

1. **状态分层混乱**：Dashboard 直接 fetch、VariantComparison 直接 fetch，但 Workbench 又全部走 store action（且 store action 不调真实 API）。建议统一所有数据访问走 store/selector + 统一的 `safeFetch`。
2. **派生数据应放 selector**：`recentAnalyses`、`activeProjects`、`availableSamples`、`filteredBatches`、`comparisonResults`、`stats` 都属于派生数据，可在 store 中以 selector 暴露并使用 `zustand/shallow` 或独立 hook，减少子树渲染。
3. **重复业务逻辑下沉**：
   - 比对聚合（前端兜底 vs 后端） → `@shared/compareVariants.ts`
   - 报告 commandLines / inputFileHashes / variantTypeData → `@shared/reportBuilder.ts`
   - 分析结果汇总（snp/indel/path 比例） → `@shared/summarizeVariants.ts`
4. **依赖项过宽**：
   - Dashboard `useEffect([analyses.length, samples.length, variants.length])` → 任一长度变化都重新拉 stats
   - VariantComparison `useEffect([selectedSampleIds, variants])` → variants 引用变化即重新比对
   - 建议改用稳定的 hash 或显式时间戳，避免无意义请求。
5. **副作用与 UI 解耦**：进度条 `Math.random()` 应一次性放入 mock 数据或在 store 初始化阶段计算，避免 UI 不稳定。
