# P0 页面设计规格文档

> 版本：v1.0 | 日期：2026-04-10 | 状态：初稿

---

## 全局设计规范

### 色彩系统

| Token | 色值 | 用途 |
|---|---|---|
| `color-primary` | `#0A1628` | 主背景/深色区背景 |
| `color-accent` | `#00D4AA` | 强调色/CTA/高亮 |
| `color-accent-hover` | `#00B894` | 强调色 hover 态 |
| `color-accent-glow` | `rgba(0, 212, 170, 0.2)` | 发光/投影色 |
| `color-bg-light` | `#FFFFFF` | 浅色内容区背景 |
| `color-bg-subtle` | `#F7F9FC` | 次级浅背景 |
| `color-text-dark` | `#0A1628` | 深色区主文字 |
| `color-text-light` | `#FFFFFF` | 深色区主文字（白） |
| `color-text-muted` | `#8A9BB0` | 次级文字 |
| `color-border` | `rgba(255,255,255,0.1)` | 深色区边框 |
| `color-border-light` | `rgba(10,22,40,0.1)` | 浅色区边框 |

### 字体

| Token | 值 |
|---|---|
| `font-family` | `"Inter", "PingFang SC", "Microsoft YaHei", sans-serif` |
| `font-heading` | 700 weight |
| `font-body` | 400 weight |
| `font-size-hero` | 56px / 1.1 line-height |
| `font-size-h1` | 40px / 1.2 |
| `font-size-h2` | 32px / 1.3 |
| `font-size-h3` | 24px / 1.4 |
| `font-size-body` | 16px / 1.6 |
| `font-size-small` | 14px / 1.5 |

### 间距系统

基于 8px 网格：`4 / 8 / 16 / 24 / 32 / 48 / 64 / 96 / 128 px`

### 圆角

- 卡片：`12px`
- 按钮：`8px`
- 输入框：`8px`
- 小标签：`4px`

### 阴影

| Token | 值 |
|---|---|
| `shadow-card` | `0 4px 24px rgba(10, 22, 40, 0.08)` |
| `shadow-card-hover` | `0 8px 40px rgba(10, 22, 40, 0.16)` |
| `shadow-glow` | `0 0 24px rgba(0, 212, 170, 0.25)` |

---

## 第1页：首页

---

### 1.1 布局结构

页面总览（从上到下）：

```
[Navigation Bar]          固定顶部，高度 64px
[Hero Section]            全屏高度，min-height: 100vh，深色背景
[Business Cards Section] 浅色背景，padding: 96px 0
[Numbers Section]         浅色背景，padding: 80px 0
[Case Preview Section]    浅色背景，padding: 80px 0
[Bottom CTA Section]      深色背景，padding: 96px 0
[Footer]                  深色背景，高度 80px
```

#### Navigation Bar
- 位置：页面最顶部，position: fixed，z-index: 100
- 高度：64px
- 左侧：Logo（SVG 或文字）
- 右侧：导航链接（首页 / 业务 / 案例 / 关于），间距 32px
- 背景：深色 `rgba(10,22,40,0.9)` + backdrop-filter blur(12px)

#### Hero Section
- 位置：Navigation Bar 下方
- 最小高度：100vh，内容垂直居中
- 背景：`#0A1628` 深色 + 右上角放射状渐变 `radial-gradient(ellipse at 80% 20%, rgba(0,212,170,0.15) 0%, transparent 60%)` + 左下角辅助渐变
- 装饰层：粒子动画或几何线条（SVG/Canvas），opacity: 0.4
- 最大内容宽度：1200px，水平居中
- 内部元素：
  - 主标题：居中，font-size: 56px，字重 700，颜色 #FFFFFF，行高 1.1
  - 副标题：主标题下方 24px，font-size: 20px，颜色 rgba(255,255,255,0.7)，行高 1.6
  - CTA按钮：副标题下方 48px，居中，Primary Button（见组件章节）

#### Business Cards Section（三大业务卡片区）
- 背景：`#FFFFFF` 浅色
- 内边距：96px 水平，桌面端左右 padding: 120px
- 区域标题：font-size: 32px，字重 700，颜色 #0A1628，text-align: center，下方 64px 留白
- 卡片容器：display: flex，gap: 32px，max-width: 1200px，居中
- 每张卡片：flex: 1，min-width: 280px，max-width: 380px
- 卡片内部：图标区（64x64px）+ 标题（20px）+ 描述文字（16px）+ 了解更多链接

#### Numbers Section（数字亮点区）
- 背景：`#F7F9FC`
- 内边距：80px 0
- 布局：flex 三列，max-width: 1200px，居中，gap: 48px
- 每列：数字（font-size: 64px，字重 700，颜色 #00D4AA）+ 单位（font-size: 24px）+ 说明文字（16px，颜色 #8A9BB0）

#### Case Preview Section（案例预览区）
- 背景：`#FFFFFF`
- 内边距：80px 0
- 区域标题：font-size: 32px，字重 700，颜色 #0A1628，text-align: center，下方 64px
- 单个案例卡片：max-width: 800px，居中；布局：左侧图片（40%宽）+ 右侧文字（60%宽）
- 案例内容：客户行业标签 + 项目标题 + 一句话描述 + 查看详情链接

#### Bottom CTA Section
- 背景：`#0A1628` 深色
- 内边距：96px 0
- 布局：内容居中，max-width: 600px
- 文案：font-size: 36px，字重 700，颜色 #FFFFFF
- 表单入口按钮：Primary Button

#### Footer
- 背景：`#0A1628`
- 高度：80px
- 内容：版权文字居中，font-size: 14px，颜色 rgba(255,255,255,0.5)

---

### 1.2 组件清单

| 组件名 | 用途 | 所在区域 |
|---|---|---|
| NavBar | 顶部导航栏 | 全局 |
| PrimaryButton | 主CTA按钮 | Hero、Bottom CTA |
| SecondaryButton | 次级按钮（了解更多） | 业务卡片、案例卡片 |
| BusinessCard | 业务能力卡片 | Business Cards Section |
| NumberBlock | 数字亮点块 | Numbers Section |
| CaseCard | 案例预览卡片 | Case Preview Section |
| Footer | 页脚 | 全局 |

---

### 1.3 动效描述

#### 进入动画（页面加载时）

| 元素 | 动画类型 | 时长 | 缓动 | 延迟 |
|---|---|---|---|---|
| Hero 主标题 | opacity 0→1, translateY(24px→0) | 600ms | ease-out | 200ms |
| Hero 副标题 | opacity 0→1, translateY(24px→0) | 600ms | ease-out | 400ms |
| Hero CTA按钮 | opacity 0→1, translateY(24px→0) | 600ms | ease-out | 600ms |
| Hero 装饰粒子/线条 | opacity 0→1 | 1000ms | ease-out | 0ms |
| 业务卡片（依次） | opacity 0→1, translateY(32px→0) | 500ms | ease-out | 0/100/200ms 每张 |
| 数字块（依次） | opacity 0→1, translateY(24px→0) | 500ms | ease-out | 0/100/200ms |
| 案例卡片 | opacity 0→1, translateY(32px→0) | 600ms | ease-out | 0ms |

#### Hover 效果

| 组件 | Hover 效果 |
|---|---|
| NavBar 链接 | 文字颜色从 rgba(255,255,255,0.7) → #FFFFFF，底部 2px #00D4AA 下划线 |
| PrimaryButton | 背景 #00D4AA → #00B894，box-shadow 0 0 20px rgba(0,212,170,0.4) |
| BusinessCard | transform: translateY(-8px)，box-shadow 增强，顶部边框 2px #00D4AA |
| NumberBlock 数字 | 无特殊hover，轻微 scale(1.02) |
| CaseCard | box-shadow 增强，图片区域轻微放大 scale(1.03) |
| SecondaryButton | 文字颜色 → #00D4AA，右侧箭头 translateX(4px) |

#### 页面滚动动效

- 业务卡片、数字块、案例卡片使用 IntersectionObserver 触发进入动画（Stagger 效果）

---

### 1.4 响应式策略

#### 桌面端（≥1200px）
- 容器最大宽度：1200px，居中
- 导航栏：完整展示所有链接
- 卡片：三列布局，gap: 32px
- 数字：三列布局

#### 平板端（768px ~ 1199px）
- 容器宽度：100% - 64px
- 导航栏：保留 Logo + 三个链接，汉堡菜单收起
- 卡片：gap: 24px，字号略微缩小
- 数字：三列，数字字号 48px
- Hero 主标题：40px

#### 手机端（< 768px）
- 容器宽度：100% - 32px
- 导航栏：仅 Logo + 汉堡菜单
- Hero 主标题：32px，副标题 18px，CTA按钮全宽
- 卡片：单列，gap: 24px
- 数字：单列居中，数字字号 48px
- 案例卡片：单列，图片在上文字在下
- 底部CTA：单列居中

---

### 1.5 组件状态

#### PrimaryButton

| 状态 | 背景色 | 文字色 | 边框 | 阴影 | 游标 |
|---|---|---|---|---|---|
| Normal | `#00D4AA` | `#FFFFFF` | none | none | pointer |
| Hover | `#00B894` | `#FFFFFF` | none | `0 0 20px rgba(0,212,170,0.4)` | pointer |
| Active | `#009B7D` | `#FFFFFF` | none | none | pointer |
| Disabled | `rgba(0,212,170,0.3)` | `rgba(255,255,255,0.5)` | none | none | not-allowed |
| Loading | `#00D4AA` | transparent | none | none | not-allowed（spinner 覆盖） |

#### SecondaryButton

| 状态 | 背景色 | 文字色 | 边框 | 效果 |
|---|---|---|---|---|
| Normal | transparent | `#0A1628` | 1.5px `#0A1628` | 无 |
| Hover | transparent | `#00D4AA` | 1.5px `#00D4AA` | 箭头右移 4px |
| Active | transparent | `#009B7D` | 1.5px `#009B7D` | 无 |
| Disabled | transparent | `rgba(10,22,40,0.3)` | 1.5px `rgba(10,22,40,0.3)` | 无 |

#### BusinessCard

| 状态 | 效果 |
|---|---|
| Normal | `shadow-card`，白色背景，圆角 12px |
| Hover | `translateY(-8px)`，`shadow-card-hover`，顶部 2px #00D4AA 边框 |
| Focus | 同 Hover + 轮廓 ring 2px #00D4AA |

---

## 第2页：AI+产品规划 业务页

---

### 2.1 布局结构

页面总览：

```
[Navigation Bar]           固定顶部，高度 64px
[Banner Section]          深色背景，高度 280px（含面包屑）
[Capabilities Section]     浅色背景，padding: 96px 0
[Pain Point Comparison]    浅色背景，padding: 80px 0
[Case Display Section]     浅色背景，padding: 80px 0
[Workflow Section]         深色背景，padding: 96px 0
[CTA Section]              深色背景，padding: 80px 0
[Footer]                   深色背景，高度 80px
```

#### Banner Section
- 高度：280px（含顶部内边距），内容垂直居中
- 背景：`#0A1628` + 底部渐变 `linear-gradient(to bottom, rgba(0,212,170,0.08) 0%, transparent 100%)`
- 内边距：顶部 128px（含NavBar 64px），水平 120px
- 内容顺序：
  1. 面包屑：font-size: 14px，颜色 rgba(255,255,255,0.5)，格式 "首页 > 业务 > AI+产品规划"
  2. 业务名称：font-size: 40px，字重 700，颜色 #FFFFFF，下方 8px
  3. 英文副标题：font-size: 18px，颜色 rgba(255,255,255,0.6)，下方 12px
  4. 价值主张一句话：font-size: 20px，颜色 #00D4AA

#### Capabilities Section（能力拆解区）
- 背景：`#FFFFFF`
- 内边距：96px 0
- 区域标题：font-size: 32px，字重 700，颜色 #0A1628，居中，下方 64px
- 布局：flex 三列，gap: 32px，max-width: 1200px，居中
- 每张能力卡片：白色背景，圆角 12px，padding: 40px 32px
- 卡片内：图标（48x48px，#00D4AA色）+ 标题（20px，加粗）+ 说明文字（16px，#8A9BB0）

#### Pain Point Comparison Section（痛点对照区）
- 背景：`#F7F9FC`
- 内边距：80px 0
- 区域标题：font-size: 32px，字重 700，颜色 #0A1628，居中，下方 64px
- 布局：左右两列，max-width: 1100px，居中，gap: 48px
- 左列（痛点）：标题"传统挑战" + 3~4个痛点项，每项左侧红色警示图标
- 右列（方案）：标题"AI 解决方案" + 3~4个方案项，每项左侧绿色勾选图标
- 每列内部：每项垂直排列，间距 24px，每项包含图标（24px）+ 标题（16px加粗）+ 描述（14px）

#### Case Display Section（案例展示区）
- 背景：`#FFFFFF`
- 内边距：80px 0
- 区域标题：font-size: 32px，字重 700，颜色 #0A1628，居中，下方 64px
- 布局：两列，gap: 48px，max-width: 1200px，居中
- 每张案例卡片：白色背景，圆角 12px，overflow: hidden
- 卡片顶部：图片区域，高度 200px
- 卡片内容（padding: 32px）：
  - 客户行业标签（小标签，#00D4AA背景）
  - 项目标题（24px加粗）
  - Problem（痛点）：带 ❌ 图标，14px，红色
  - Solution（方案）：带 💡 图标，14px，蓝色
  - Result（成果）：带 ✅ 图标，16px，绿色加粗，放在最下方
- 两张卡片可选择不同行业的案例以作区分

#### Workflow Section（工作流区）
- 背景：`#0A1628`
- 内边距：96px 0
- 区域标题：font-size: 32px，字重 700，颜色 #FFFFFF，居中，下方 64px
- 横向流程：flex 横向排列，gap: 0，max-width: 1100px，居中
- 步骤数量：4~5步
- 每步：宽度 flex: 1，min-width: 160px
- 步骤内部：上方数字圆圈（40px直径，#00D4AA填充，白色数字）+ 步骤名称（16px，白色）+ 步骤描述（14px，rgba白色）
- AI介入节点：在对应步骤的数字圆圈外侧额外加发光效果 `box-shadow: 0 0 16px rgba(0,212,170,0.5)`，描述文字前加 🤖 标识
- 步骤间连接线：1px虚线，颜色 rgba(255,255,255,0.2)，位于数字圆圈下方
- 步骤容器底部：对应步骤英文标签

#### CTA Section
- 背景：`#0A1628`
- 内边距：80px 0
- 布局：内容居中，max-width: 700px
- 文案：font-size: 28px，字重 700，颜色 #FFFFFF，下方 12px
- 副文案：font-size: 16px，颜色 rgba(255,255,255,0.6)，下方 40px
- 主CTA（PrimaryButton）+ 次CTA（SecondaryButton，ghost样式）并排，间距 16px

---

### 2.2 组件清单

| 组件名 | 用途 | 所在区域 |
|---|---|---|
| NavBar | 顶部导航栏 | 全局 |
| Breadcrumb | 面包屑导航 | Banner Section |
| TagBadge | 行业标签 | Case Card |
| CapabilityCard | 能力卡片 | Capabilities Section |
| ComparisonColumn | 对照列（痛点/方案） | Pain Point Comparison |
| CaseCardP2 | 业务页案例卡片 | Case Display Section |
| WorkflowStep | 工作流步骤 | Workflow Section |
| PrimaryButton | 主CTA | CTA Section |
| GhostButton | 次CTA幽灵按钮 | CTA Section |
| Footer | 页脚 | 全局 |

---

### 2.3 动效描述

#### 进入动画

| 元素 | 动画类型 | 时长 | 缓动 | 触发 |
|---|---|---|---|---|
| Banner 内容 | opacity 0→1, translateY(20px→0) | 600ms | ease-out | 页面加载 |
| CapabilityCard（依次） | opacity 0→1, translateY(32px→0) | 500ms | ease-out | 0/120/240ms stagger |
| 对照列（左→右） | opacity 0→1, translateX(-24px→0) / translateX(24px→0) | 600ms | ease-out | IntersectionObserver |
| CaseCard（依次） | opacity 0→1, translateY(32px→0) | 600ms | ease-out | 0/200ms stagger |
| WorkflowStep（依次） | opacity 0→1, translateY(24px→0) | 400ms | ease-out | 0/100/200/300ms stagger |

#### Hover 效果

| 组件 | Hover 效果 |
|---|---|
| CapabilityCard | `translateY(-8px)`，顶部 2px #00D4AA，阴影增强 |
| ComparisonColumn 项目 | 图标轻微放大 scale(1.1)，文字颜色加深 |
| CaseCardP2 | 整体 `translateY(-4px)`，box-shadow 增强，图片区域 scale(1.03) |
| WorkflowStep | AI节点光晕加强，普通节点数字圆圈变为 #00D4AA 外环 |
| GhostButton | 背景 `rgba(255,255,255,0.08)` 填充，边框 #00D4AA |

#### 滚动动效

- Capabilities / 对照列 / 案例卡片 / 工作流均通过 IntersectionObserver 触发进入动画
- 工作流在滚动时，连接线有进度填充动画（scaleX 从0到1）

---

### 2.4 响应式策略

#### 桌面端（≥1200px）
- 容器最大宽度：1200px
- 工作流：横向完整展示，步骤间距均匀

#### 平板端（768px ~ 1199px）
- 容器宽度：100% - 64px
- 能力卡片：3列变 2列 + 1列居中（第三张）
- 对照列：左右变为上下堆叠
- 案例卡片：2列变单列
- 工作流：4步横向，缩小字号和圆圈尺寸

#### 手机端（< 768px）
- 容器宽度：100% - 32px
- Banner 高度：220px，主标题 28px
- 能力卡片：单列
- 对照列：完全上下堆叠，各有小标题区分
- 案例卡片：单列，图片上文字下
- 工作流：改为纵向布局，连接线变为垂直虚线，AI节点标注在左侧

---

### 2.5 组件状态

#### CapabilityCard

| 状态 | 效果 |
|---|---|
| Normal | `shadow-card`，白色背景，圆角 12px，图标颜色 #00D4AA |
| Hover | `translateY(-8px)`，`shadow-card-hover`，顶部 2px #00D4AA |
| Focus | 同 Hover + ring 2px #00D4AA |

#### WorkflowStep

| 状态 | 数字圆圈 | 描述文字 | 光晕 |
|---|---|---|---|
| Normal（非AI节点） | 背景 transparent，border 2px rgba(255,255,255,0.3)，文字白色 | rgba白色 | 无 |
| Hover（非AI节点） | border 2px #00D4AA | 文字白色 | 无 |
| AI Node Normal | 背景 #00D4AA，文字白色 | 文字 #00D4AA | `0 0 16px rgba(0,212,170,0.5)` |
| AI Node Hover | 背景 #00B894 | 文字 #00B894 | `0 0 24px rgba(0,212,170,0.7)` |
| Completed | 背景 #00D4AA（实心），对勾覆盖数字位置 | — | — |

#### GhostButton（次CTA）

| 状态 | 背景 | 边框 | 文字色 |
|---|---|---|---|
| Normal | transparent | 1.5px rgba(255,255,255,0.4) | rgba白色 |
| Hover | rgba(255,255,255,0.08) | 1.5px #00D4AA | #00D4AA |
| Active | rgba(255,255,255,0.15) | 1.5px #00B894 | #00B894 |
| Disabled | transparent | 1.5px rgba(255,255,255,0.15) | rgba白色0.3 |

---

## 第3页：联系我们页

---

### 3.1 布局结构

页面总览：

```
[Navigation Bar]   固定顶部，高度 64px
[Page Header]       深色背景，高度 180px
[Contact Section]   浅色背景，min-height: calc(100vh - 64px - 180px - 80px)
[Footer]            深色背景，高度 80px
```

#### Page Header
- 高度：180px（含NavBar）
- 背景：`#0A1628`
- 内边距：顶部 100px，水平居中
- 内容居中：页面标题（32px，700，白色）

#### Contact Section（左右分栏）

- 背景：`#FFFFFF`
- 内边距：96px 0，桌面端左右 padding: 120px
- 布局：flex 左右两栏，gap: 96px，max-width: 1200px，居中

##### 左栏：联系信息（约40%宽度）

- 区域标题："联系我们"（28px，700，#0A1628）
- 联系信息列表（垂直排列，间距 32px）：
  - 地址项：图标（24px，#00D4AA）+ 标签（14px，#8A9BB0）+ 内容（16px，#0A1628）
  - 电话项：同上
  - 邮箱项：同上
  - 商务合作二维码：120x120px，带说明文字
- 社交媒体图标行（可选）：微博/微信/抖音等，间距 16px

##### 右栏：联系表单（约60%宽度）

- 表单容器：白色背景，圆角 12px，padding: 48px，box-shadow: shadow-card
- 表单字段（精简，4个字段）：
  1. 姓名（TextInput）
  2. 公司名称（TextInput）
  3. 手机号或邮箱（TextInput，二选一）
  4. 合作意向（Select 下拉：AI+工业设计 / AI+产品规划 / AI+电商运营 / 其他）
  5. 留言（TextArea，3行，可选）
- 提交按钮：PrimaryButton，宽度 100%
- 表单底部：隐私提示小字（12px，#8A9BB0）

---

### 3.2 组件清单

| 组件名 | 用途 | 所在区域 |
|---|---|---|
| NavBar | 顶部导航栏 | 全局 |
| ContactInfoBlock | 联系信息块 | Contact Section 左栏 |
| ContactIcon | 联系信息图标 | ContactInfoBlock |
| QRCodeBlock | 二维码展示 | Contact Section 左栏 |
| ContactForm | 联系表单容器 | Contact Section 右栏 |
| TextInput | 单行文本输入 | ContactForm |
| SelectInput | 下拉选择 | ContactForm |
| TextArea | 多行文本输入 | ContactForm |
| FormSubmit | 提交按钮 | ContactForm |
| Footer | 页脚 | 全局 |

---

### 3.3 动效描述

#### 进入动画

| 元素 | 动画类型 | 时长 | 缓动 | 触发 |
|---|---|---|---|---|
| Page Header | opacity 0→1 | 400ms | ease-out | 页面加载 |
| 左栏（联系信息） | opacity 0→1, translateX(-24px→0) | 600ms | ease-out | IntersectionObserver |
| 右栏（表单） | opacity 0→1, translateX(24px→0) | 600ms | ease-out | IntersectionObserver（延迟100ms） |
| 表单字段（依次） | opacity 0→1, translateY(12px→0) | 300ms | ease-out | 0/60/120/180ms stagger |

#### Hover 效果

| 组件 | Hover 效果 |
|---|---|
| 联系信息行 | 背景 rgba(0,212,170,0.05)，图标轻微放大 scale(1.1) |
| TextInput / Select / TextArea | 边框颜色 rgba(10,22,40,0.2) → #00D4AA，box-shadow 出现 |
| FormSubmit | 同 PrimaryButton Hover |

#### 交互反馈

| 动作 | 反馈 |
|---|---|
| 文本输入中 | 边框变为 #00D4AA |
| 字段验证失败 | 边框变为 #FF4D4F，下方显示错误提示文字（12px，红色） |
| 表单提交成功 | 输入区淡出，显示成功图标 + "提交成功，我们将在24小时内联系您" |
| 提交中 | 按钮文字变为 Loading spinner |

---

### 3.4 响应式策略

#### 桌面端（≥1200px）
- 容器最大宽度：1200px
- 左右分栏：40% / 60%，gap: 96px

#### 平板端（768px ~ 1199px）
- 容器宽度：100% - 64px
- 左右分栏不变，gap: 48px
- 表单字段 padding 缩减至 32px

#### 手机端（< 768px）
- 容器宽度：100% - 32px
- 左右分栏变为上下堆叠（左栏在上，右栏在下）
- 左栏内容：联系信息 + 二维码，水平排列
- 右栏表单：padding 32px，字号略微缩小
- 表单字段：全宽，每字段间距 24px

---

### 3.5 组件状态

#### TextInput

| 状态 | 边框 | 背景 | 阴影 | 提示文字 |
|---|---|---|---|---|
| Normal | 1.5px rgba(10,22,40,0.15) | #FFFFFF | none | #8A9BB0 |
| Focus | 1.5px #00D4AA | #FFFFFF | `0 0 0 3px rgba(0,212,170,0.1)` | #8A9BB0 |
| Filled | 1.5px rgba(10,22,40,0.15) | #FFFFFF | none | 跟随输入内容深色 |
| Error | 1.5px #FF4D4F | #FFF5F5 | none | #FF4D4F 错误说明 |
| Disabled | 1.5px rgba(10,22,40,0.08) | #F7F9FC | none | rgba(10,22,40,0.3) |

#### SelectInput

| 状态 | 边框 | 背景 | 右侧箭头 |
|---|---|---|---|
| Normal | 1.5px rgba(10,22,40,0.15) | #FFFFFF | #8A9BB0 |
| Open | 1.5px #00D4AA | #FFFFFF | #00D4AA（旋转180°） |
| Error | 1.5px #FF4D4F | #FFF5F5 | #FF4D4F |
| Disabled | 1.5px rgba(10,22,40,0.08) | #F7F9FC | rgba(10,22,40,0.2) |

#### TextArea

| 状态 | 边框 | 背景 | 行高 |
|---|---|---|---|
| Normal | 1.5px rgba(10,22,40,0.15) | #FFFFFF | — |
| Focus | 1.5px #00D4AA | #FFFFFF | — |
| Error | 1.5px #FF4D4F | #FFF5F5 | — |
| Disabled | 1.5px rgba(10,22,40,0.08) | #F7F9FC | — |

#### FormSubmit

| 状态 | 背景色 | 文字色 | 效果 |
|---|---|---|---|
| Normal | `#00D4AA` | `#FFFFFF` | 无 |
| Hover | `#00B894` | `#FFFFFF` | `0 0 20px rgba(0,212,170,0.4)` |
| Loading | `#00D4AA` | 白色 spinner | — |
| Success | `#52C41A` | `#FFFFFF` | — |
| Disabled | `rgba(0,212,170,0.3)` | `rgba(255,255,255,0.5)` | — |

---

## 附录

### 通用约定

- **字体加载**：优先使用系统字体栈，Inter 通过 Google Fonts 预加载
- **图片格式**：案例图片 WebP 格式，CDN 加载
- **图标库**：使用 SVG 内联图标，保证深色背景下的清晰度
- **滚动条**：自定义样式，深色主题，宽度 6px
- **焦点样式**：`outline: 2px solid #00D4AA`，`outline-offset: 3px`

### 动画性能注意事项

- 优先使用 `transform` 和 `opacity` 实现动画，避免触发重排
- 粒子/几何装饰使用 Canvas 或 CSS animation，避免阻塞主线程
- IntersectionObserver 阈值建议：0.15（即元素 15% 可见时触发）
- 避免在动画中使用 `box-shadow` 的动态变化，改用 `filter: drop-shadow()`

### 设计稿交接说明

前端开发需从本规格获取：
1. 确切色值（不可自行替换）
2. 精确间距（使用上述间距系统）
3. 组件状态描述（覆盖所有状态）
4. 动效时长和缓动曲线（统一使用 ease-out）
5. 响应式断点（1200 / 768 / 480px）
