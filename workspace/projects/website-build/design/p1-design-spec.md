# P1 页面设计规格文档

> 版本：v1.0 | 日期：2026-04-10 | 状态：初稿
> 基于 P0 设计规格文档扩展，重点定义差异部分及全新组件

---

## 全局说明

本规格覆盖 P1 三个页面的设计规格：
- **P1.1 AI+工业设计 业务页**（模板同 P0 AI+产品规划，内容替换）
- **P1.2 AI+电商运营 业务页**（模板同 AI+工业设计，内容替换）
- **P1.3 案例中心 页面**（全新页面结构，含全新组件）

**P0 已定义组件在本页面直接复用，不重复输出。** 复用组件详见 [P0 设计规格文档](./p0-design-spec.md)。

---

## P1.1 AI+工业设计 业务页

> 页面结构与 [P0 AI+产品规划业务页](./p0-design-spec.md#第2页ai产品规划-业务页) **完全一致**，以下仅列出**内容差异**。模板组件状态、动效、响应式均继承 P0 定义，无需重新实现。

### 1.1.1 模板结构（继承不变）

```
[Navigation Bar]           固定顶部，高度 64px
[Banner Section]           深色背景，高度 280px
[Capabilities Section]     浅色背景，padding: 96px 0
[Pain Point Comparison]    浅色背景，padding: 80px 0
[Case Display Section]    浅色背景，padding: 80px 0
[Workflow Section]         深色背景，padding: 96px 0
[CTA Section]              深色背景，padding: 80px 0
[Footer]                   深色背景，高度 80px
```

### 1.1.2 内容差异明细

#### Banner Section

| 字段 | AI+工业设计 | AI+产品规划（P0参考） |
|---|---|---|
| 面包屑 | 首页 > 业务 > AI+工业设计 | 首页 > 业务 > AI+产品规划 |
| 业务名称 | AI+工业设计 | AI+产品规划 |
| 英文副标题 | AI + Industrial Design | AI + Product Planning |
| 价值主张 | 从概念到量产，一站式 AI 驱动工业设计解决方案 | 从洞察到落地，AI 赋能产品规划全流程 |

#### Capabilities Section

| 序号 | 图标 | 标题 | 说明 |
|---|---|---|---|
| 能力1 | 设计工具图标 | AI 外观设计 | 基于深度学习生成多风格工业造型方案，支持 CMF（色彩/材料/工艺）智能推荐 |
| 能力2 | 结构工程图标 | 结构优化分析 | AI 仿真辅助结构强度评估，减少物理样机次数，缩短研发周期 |
| 能力3 | 制造图标 | 制造工艺适配 | 智能识别可制造性瓶颈，输出符合量产标准的工艺建议 |

> **与 P0 AI+产品规划的差异**：P0 为"需求挖掘/路线图规划/可行性评估"，P1.1 为"外观设计/结构优化/工艺适配"——三者均围绕工业设计环节展开。

#### Pain Point Comparison Section

| 对照列 | 内容 |
|---|---|
| 传统挑战 | 外观设计周期长、反复改稿；结构验证依赖物理样机，成本高；设计与制造脱节，量产困难 |
| AI 解决方案 | AI 生成多方案供选择，减少设计迭代；虚拟仿真替代部分物理测试，降低样机成本；设计与工艺同步优化，提升可量产性 |

#### Case Display Section（2张案例卡片）

**案例卡片 A**

- 行业标签：消费电子
- 项目标题：某头部手机品牌旗舰机外观设计
- Problem：设计周期紧张，传统流程需 12 周以上
- Solution：AI 生成 3 套风格方案，设计师优化，周期压缩至 6 周
- Result：**设计周期缩短 50%，首批样机通过率提升 30%**

**案例卡片 B**

- 行业标签：医疗器械
- 项目标题：手术机器人工业设计方案
- Problem：精密结构与美学需同时满足，工程师资源有限
- Solution：AI 辅助结构仿真 + 外观设计并行，输出可制造最优解
- Result：**样机迭代次数从 8 次降至 3 次，开发成本降低 40%**

> **案例卡片样式完全复用 P0 CaseCardP2 组件，仅内容替换。**

#### Workflow Section

| 步骤 | 步骤名称 | 是否AI节点 | 描述 |
|---|---|---|---|
| 1 | 需求理解 | ✗ | 业务团队深度访谈，梳理设计目标与约束 |
| 2 | AI 概念生成 | **🤖 AI** | 输入关键词/参考图，AI 生成多风格造型方案 |
| 3 | 设计方案优化 | **🤖 AI** | 设计师介入，AI 辅助快速迭代与 CMF 推荐 |
| 4 | 结构仿真验证 | **🤖 AI** | AI 驱动虚拟仿真，输出结构强度与可制造性报告 |
| 5 | 量产移交 | ✗ | 输出符合制造标准的 2D/3D 数据包 |

> **步骤结构复用 P0 WorkflowStep 组件，AI节点光晕效果不变。**

#### CTA Section

| 字段 | 内容 |
|---|---|
| 主文案 | 让 AI 成为您的工业设计团队 |
| 副文案 | 已有 50+ 制造企业选择我们，从产品概念到量产一路陪伴 |
| 主CTA按钮 | 预约咨询 |
| 次CTA按钮 | 查看更多案例 |

---

## P1.2 AI+电商运营 业务页

> 页面结构与 **P1.1 AI+工业设计业务页完全一致**，以下仅列出内容差异。

### 1.2.1 模板结构（继承不变）

```
[Navigation Bar]           固定顶部，高度 64px
[Banner Section]           深色背景，高度 280px
[Capabilities Section]     浅色背景，padding: 96px 0
[Pain Point Comparison]    浅色背景，padding: 80px 0
[Case Display Section]    浅色背景，padding: 80px 0
[Workflow Section]         深色背景，padding: 96px 0
[CTA Section]              深色背景，padding: 80px 0
[Footer]                   深色背景，高度 80px
```

### 1.2.2 内容差异明细

#### Banner Section

| 字段 | AI+电商运营 |
|---|---|
| 面包屑 | 首页 > 业务 > AI+电商运营 |
| 业务名称 | AI+电商运营 |
| 英文副标题 | AI + E-commerce Operations |
| 价值主张 | 全链路 AI 电商运营，从选品到转化实现指数级增长 |

#### Capabilities Section

| 序号 | 图标 | 标题 | 说明 |
|---|---|---|---|
| 能力1 | 选品图标 | 智能选品与定价 | AI 分析市场趋势与竞品数据，输出高潜力 SKU 矩阵与动态定价策略 |
| 能力2 | 内容图标 | AI 内容生成 | 自动生成商品主图/视频/详情页文案，支持多平台多语言适配 |
| 能力3 | 转化图标 | 精准营销转化 | 用户行为 AI 建模，个性化推荐与精准投放，显著提升 ROI |

#### Pain Point Comparison Section

| 对照列 | 内容 |
|---|---|
| 传统挑战 | 选品凭经验，市场响应慢；内容生产效率低，多平台适配成本高；用户画像粗放，投放精准度差 |
| AI 解决方案 | AI 实时监测市场信号，挖掘高增长品类；批量生成高质量内容，多平台一键分发；精细化用户分层，投放 ROI 可量化追踪 |

#### Case Display Section（2张案例卡片）

**案例卡片 A**

- 行业标签：美妆个护
- 项目标题：某新锐美妆品牌全渠道运营升级
- Problem：多平台运营团队 8 人，效率瓶颈明显
- Solution：AI 批量生成各平台商品内容，智能选品 + 动态定价同步上线
- Result：**人效提升 3.2x，月GMV 从 300 万增长至 1200 万**

**案例卡片 B**

- 行业标签：家电数码
- 项目标题：某小家电品牌爆款打造项目
- Problem：主打单品流量见顶，转化率持续下滑
- Solution：AI 分析用户评论数据，定位产品优化点，同步重塑详情页视觉与话术
- Result：**单品转化率从 1.8% 提升至 5.6%，ROI 达到 1:12** |

#### Workflow Section

| 步骤 | 步骤名称 | 是否AI节点 | 描述 |
|---|---|---|---|
| 1 | 数据洞察 | ✗ | 接入客户历史销售/流量数据，梳理运营现状 |
| 2 | AI 选品策略 | **🤖 AI** | 实时市场扫描，输出高潜力品类与定价区间建议 |
| 3 | AI 内容工厂 | **🤖 AI** | 批量生成主图/视频/文案，多平台适配自动分发 |
| 4 | 智能投放优化 | **🤖 AI** | 实时监控 ROI，自动调整投放策略与人群定向 |
| 5 | 数据复盘迭代 | ✗ | 周/月度数据复盘，持续优化运营策略 |

#### CTA Section

| 字段 | 内容 |
|---|---|
| 主文案 | 用 AI 重新定义电商增长逻辑 |
| 副文案 | 已帮助 30+ 品牌实现电商业务规模化增长，平均 ROI 提升 250% |
| 主CTA按钮 | 立即咨询 |
| 次CTA按钮 | 了解更多案例 |

---

## P1.3 案例中心 页面

> 全新页面，以下完整输出所有组件设计规格。

### 1.3.1 布局结构

```
[Navigation Bar]          固定顶部，高度 64px
[Page Header]              深色背景，高度 200px
[Filter Section]          浅色背景，padding: 48px 0（筛选器粘性定位）
[Case Grid Section]        浅色背景，padding: 64px 0
[Bottom CTA Section]       深色背景，padding: 80px 0
[Footer]                   深色背景，高度 80px
```

#### Page Header
- 高度：200px（含 NavBar），内容垂直居中
- 背景：`#0A1628`
- 内边距：顶部 100px，水平居中
- 内容居中：页面标题（36px，700，白色）+ 副标题（16px，rgba白色，页面说明文字）

#### Filter Section（筛选器区域）
- 背景：`#FFFFFF`
- 内边距：48px 0
- **粘性定位**：`position: sticky; top: 64px; z-index: 50`（贴在 NavBar 下方）
- 底部边框：1px `rgba(10,22,40,0.08)`，与下方内容区形成分割
- 筛选维度：行业 + 业务线（双维度组合筛选）
- 布局：flex 横向排列，gap: 48px，max-width: 1200px，居中

#### Case Grid Section（案例网格）
- 背景：`#F7F9FC`
- 内边距：64px 0
- 布局：CSS Grid，`grid-template-columns: repeat(3, 1fr)`，gap: 32px，max-width: 1200px，居中
- 每行案例卡片数量：桌面 3 列，平板 2 列，手机 1 列

#### Bottom CTA Section
- 背景：`#0A1628`
- 内边距：80px 0
- 布局：内容居中，max-width: 700px
- 文案：font-size: 28px，字重 700，颜色 #FFFFFF，下方 12px
- 副文案：font-size: 16px，颜色 rgba(255,255,255,0.6)，下方 40px
- CTA按钮：PrimaryButton（"没有找到合适案例？告诉我们您的行业"）

---

### 1.3.2 组件清单（全新组件）

| 组件名 | 用途 | 备注 |
|---|---|---|
| NavBar | 顶部导航栏 | 复用 P0 |
| FilterBar | 多维度筛选器 | P1 全新 |
| FilterTag | 单个筛选标签 | P1 全新 |
| FilterTagGroup | 筛选标签组（行业/业务线） | P1 全新 |
| CaseCardGrid | 案例卡片网格容器 | P1 全新 |
| CaseCardV2 | 案例中心专用案例卡片 | P1 全新，与 P0 CaseCardP2 完全不同 |
| EmptyState | 无匹配结果空状态 | P1 全新 |
| PrimaryButton | 主CTA | 复用 P0 |
| Footer | 页脚 | 复用 P0 |

---

### 1.3.3 组件详细规格

---

#### FilterTag（筛选标签）

单个筛选标签的外观规格：

| 状态 | 背景色 | 文字色 | 边框 |
|---|---|---|---|
| Normal（未选中） | transparent | `#8A9BB0` | 1.5px `rgba(10,22,40,0.15)` |
| Hover | `rgba(0,212,170,0.08)` | `#0A1628` | 1.5px `rgba(0,212,170,0.3)` |
| Selected（选中） | `#00D4AA` | `#FFFFFF` | none |
| Selected Hover | `#00B894` | `#FFFFFF` | none |

- 圆角：20px（胶囊形状）
- 内边距：6px 16px
- 字号：14px
- 字重：500
- 过渡：all 200ms ease

#### FilterTagGroup（筛选标签组）

- 每组包含：组标签（14px，`#8A9BB0`，组标签如"行业"/"业务线"）+ 标签行（flex 横向排列，gap: 8px，wrap: nowrap，溢出横向滚动）
- 组内间距：标签之间 8px，组标签与标签行间距 8px
- **溢出横向滚动**：标签行超出容器宽度时显示横向滚动条，滚动条高度 4px，颜色 `rgba(10,22,40,0.1)`，thumb 颜色 `rgba(10,22,40,0.2)`
- **选中互斥逻辑**：同组标签之间单选（选中A则取消B）；不同组之间"且"关系（行业=医疗 ∩ 业务线=工业设计）

#### FilterBar（筛选器）

- 布局：双行，第一行业务线标签组，第二行行业标签组（两行之间间距 16px）
- 筛选维度定义：

**行业维度**（至少6个选项）：
- 消费电子
- 医疗器械
- 美妆个护
- 家电数码
- 汽车配件
- 工业制造
- 其他

**业务线维度**（3个选项）：
- AI+工业设计
- AI+产品规划
- AI+电商运营

- 已选标签清除：每个已选标签右侧显示 × 图标（12px），hover 时显示，点击清除该标签
- **全部清除按钮**：当存在任意已选标签时，FilterBar 右侧显示"清除全部"文字链接（14px，`#8A9BB0`），hover → `#00D4AA`

---

#### CaseCardV2（案例中心案例卡片）

> 与 P0 CaseCardP2（业务页内嵌案例卡片）完全不同，P1 案例中心使用独立卡片规格。

**卡片整体**

- 背景：`#FFFFFF`
- 圆角：12px
- box-shadow：`shadow-card`（`0 4px 24px rgba(10, 22, 40, 0.08)`）
- Hover：`shadow-card-hover`（`0 8px 40px rgba(10, 22, 40, 0.16)`），transform: translateY(-6px)
- overflow: hidden
- 宽度：填满 Grid 列（无固定宽度，通过 Grid 自动均分）
- **最小高度**：440px（保证卡片高度一致）

**卡片顶部区域（高度 220px）**

- 图片背景：`background-size: cover`，默认颜色 `#F7F9FC` 占位
- 客户 logo（灰化）叠加在图片上方右下角：宽 80px × 高 40px，背景白色 padding: 8px，圆角 4px，`opacity: 0.7`，`mix-blend-mode: multiply`
- 行业标签叠加在图片上方左上角：小标签（Overline 风格，12px，letter-spacing 0.08em，全大写），背景 `rgba(10,22,40,0.7)`，文字白色，padding: 4px 12px，圆角 4px

**卡片内容区域（padding: 28px）**

| 元素 | 规格 |
|---|---|
| 项目描述 | font-size: 16px，字重 600，颜色 `#0A1628`，行高 1.5，下方 20px，最多显示3行（超出行尾...截断） |
| 核心数据指标行 | flex 横向，gap: 16px，最多3个指标，每个指标：数字（28px，700，`#00D4AA`）+ 单位/说明（12px，`#8A9BB0`） |
| 分割线 | 上方数据指标行与下方 CTA 之间，1px `rgba(10,22,40,0.08)`，margin: 20px 0 |
| CTA 链接 | "查看详情 →"，font-size: 14px，颜色 `#00D4AA`，hover → `#00B894`，右侧箭头 hover 时 translateX(4px) |

**卡片内容区底部边距**：28px（保证卡片底部呼吸感）

---

#### EmptyState（空状态）

> 当筛选器组合无匹配结果时显示此组件。

**视觉规格**

- 容器：居中，max-width: 400px，padding: 80px 0
- 插图区：使用简约 SVG 插图（文件柜/空盒子等隐喻），尺寸 120x120px，`opacity: 0.4`
- 主文案：font-size: 20px，字重 600，颜色 `#0A1628`，居中，下方 8px
- 副文案：font-size: 14px，颜色 `#8A9BB0`，居中，下方 32px
- 按钮：PrimaryButton（"清除筛选条件"）

**交互规格**

- 点击"清除筛选条件"：重置所有 FilterTag 为未选中状态，案例网格重新渲染（显示全部案例）

---

### 1.3.4 动效描述

#### 进入动画

| 元素 | 动画类型 | 时长 | 缓动 | 触发 |
|---|---|---|---|---|
| Page Header | opacity 0→1 | 400ms | ease-out | 页面加载 |
| FilterBar | opacity 0→1 | 300ms | ease-out | 页面加载（延迟100ms） |
| CaseCardV2（依次 stagger） | opacity 0→1, translateY(24px→0) | 500ms | ease-out | IntersectionObserver，0/80/160/240ms stagger（最多6张） |
| EmptyState | opacity 0→1, scale(0.95→1) | 400ms | ease-out | 筛选无结果时立即显示 |
| Bottom CTA | opacity 0→1, translateY(24px→0) | 500ms | ease-out | IntersectionObserver |

#### Hover 效果

| 组件 | Hover 效果 |
|---|---|
| FilterTag | 背景/边框颜色变化（见组件状态表） |
| CaseCardV2 | `translateY(-6px)`，`shadow-card-hover`，图片区域 scale(1.03) |
| CTA 链接文字 | 箭头 translateX(4px) |
| EmptyState 清除按钮 | 同 PrimaryButton Hover |

#### 筛选交互反馈

| 动作 | 反馈 |
|---|---|
| 点击未选中标签 | 标签立即变为 Selected 状态，案例网格 fade 过渡重新渲染（opacity 0→1，200ms） |
| 点击已选中标签（清除） | 标签恢复 Normal 状态，网格重新渲染 |
| 点击"清除全部" | 所有标签恢复 Normal，网格重新渲染 |

---

### 1.3.5 响应式策略

#### 桌面端（≥1200px）
- 容器最大宽度：1200px
- FilterBar：双行完整展示（第一行业务线，第二行行业）
- Case Grid：3 列，gap: 32px

#### 平板端（768px ~ 1199px）
- 容器宽度：100% - 64px
- FilterBar：双行不变，标签组允许横向滚动
- Case Grid：2 列，gap: 24px
- CaseCardV2 最小高度：400px

#### 手机端（< 768px）
- 容器宽度：100% - 32px
- FilterBar：双行不变，标签行横向滚动（标签不换行）
- Case Grid：单列，gap: 24px
- CaseCardV2 最小高度：auto（内容自适应）
- Page Header 高度：160px

---

### 1.3.6 组件状态

#### FilterTag

| 状态 | 背景色 | 文字色 | 边框 |
|---|---|---|---|
| Normal | transparent | #8A9BB0 | 1.5px rgba(10,22,40,0.15) |
| Hover | rgba(0,212,170,0.08) | #0A1628 | 1.5px rgba(0,212,170,0.3) |
| Selected | #00D4AA | #FFFFFF | none |
| Selected Hover | #00B894 | #FFFFFF | none |

#### CaseCardV2

| 状态 | 效果 |
|---|---|
| Normal | shadow-card，白色背景，圆角 12px |
| Hover | translateY(-6px)，shadow-card-hover，图片 scale(1.03) |
| Focus | 同 Hover + ring 2px #00D4AA |

#### EmptyState

| 状态 | 效果 |
|---|---|
| Visible | opacity 1, scale 1 |
| Hidden（存在匹配结果） | display: none（不渲染） |

---

## 附录：P1 复用 P0 组件清单

以下组件在 P1 页面中**直接复用**，无需重新实现：

| 组件 | 来源页面 | 用于 |
|---|---|---|
| NavBar | P0 首页 | 所有 P1 页面 |
| PrimaryButton | P0 首页 | 所有 P1 页面 CTA |
| SecondaryButton | P0 首页 | 业务页次CTA |
| GhostButton | P0 AI+产品规划 | 业务页 CTA Section |
| Footer | P0 首页 | 所有 P1 页面 |
| Breadcrumb | P0 AI+产品规划 | 业务页 Banner Section |
| CapabilityCard | P0 AI+产品规划 | 业务页 Capabilities Section |
| ComparisonColumn | P0 AI+产品规划 | 业务页 Pain Point Comparison |
| WorkflowStep | P0 AI+产品规划 | 业务页 Workflow Section |
| TagBadge | P0 AI+产品规划 | 业务页案例标签 |

---

*本规格文档为 P1 页面交付物，前端开发可直接依据此文档实现。如有界面细节疑问，请联系设计师确认。*
