# 关于我们页 — 设计规格文档

> 版本：v1.0 | 日期：2026-04-10 | 状态：初稿
> 继承P0/P1全局设计规范，以下为"关于我们"页面专用规格补充

---

## 1. 页面结构

```
[Navigation Bar]          固定顶部，高度 64px（复用P0）
[Hero Banner]             深色背景，min-height: 60vh
[About Section]            浅色背景，padding: 96px 0
[Team Section]             浅色背景，padding: 96px 0
[Timeline Section]          浅色背景，padding: 96px 0
[Credentials Section]       浅色背景，padding: 96px 0
[Client Logo Section]       深色背景，padding: 96px 0
[Bottom CTA Section]        深色背景，padding: 80px 0
[Footer]                    深色背景，高度 80px（复用P0）
```

---

## 2. 各区块详细规格

---

### 2.1 Hero Banner

- **高度**：min-height: 60vh，内容垂直居中
- **背景**：`#0A1628` + 右侧渐变 `radial-gradient(ellipse at 90% 50%, rgba(0,212,170,0.12) 0%, transparent 60%)`
- **装饰层**：与Hero区一致的粒子/几何线条动画，opacity 0.35
- **内容（居中对齐）**：
  - 页面主标题（中文）：font-size: 52px，字重700，颜色#FFFFFF，行高1.1
  - 英文副标题：font-size: 18px，颜色rgba(255,255,255,0.5)，letter-spacing 0.1em，下方16px
  - 引导语：font-size: 20px，颜色rgba(255,255,255,0.75)，max-width: 640px，居中，下方0
- **动效**：进入动画同P0 Hero，标题/副标题/引导语依次淡入上移，间隔200ms

---

### 2.2 About Section（公司简介）

- **背景**：`#FFFFFF`
- **内边距**：96px 0，桌面端左右 padding: 120px
- **布局**：居中，max-width: 900px
- **内容**：
  - 区域小标题："我们是谁"（Overline风格，12px，letter-spacing 0.1em，颜色#00D4AA，下方8px）
  - 正文段落：font-size: 18px，行高1.8，颜色#0A1628，下方0
- **动效**：IntersectionObserver 触发 fade + translateY(24px→0)，600ms ease-out

---

### 2.3 Team Section（团队介绍）

- **背景**：`#F7F9FC`
- **内边距**：96px 0，桌面端左右 padding: 120px
- **区域标题**：font-size: 32px，字重700，颜色#0A1628，居中，下方64px
- **团队卡片网格**：CSS Grid，`grid-template-columns: repeat(5, 1fr)`，gap: 24px，max-width: 1200px，居中
  - **注意**：5列布局为桌面端；平板端3列；手机端2列（最后一行可能不填满）
- **每张团队卡片**：
  - 尺寸：flex: 1，最小宽度0
  - 圆形头像区：宽度100%，aspect-ratio 1:1，最大高度220px，背景#E8ECF2占位，圆形裁切（border-radius: 50%）
  - 姓名：font-size: 18px，字重700，颜色#0A1628，居中，下方4px
  - 职位：font-size: 13px，颜色#8A9BB0，居中，下方12px
  - 标签语：font-size: 13px，颜色#00D4AA，居中，max-width: 160px，line-height 1.4
  - 底部装饰线：2px宽，#00D4AA，从中间向两侧渐隐（透明→#00D4AA→透明）
- **Hover效果**：卡片整体 translateY(-6px)，阴影增强，头像轻微放大scale(1.03)
- **动效**：卡片依次stagger进入动画，0/80/160/240/320ms，translateY(32px→0)，500ms ease-out

---

### 2.4 Timeline Section（发展历程）

- **背景**：`#FFFFFF`
- **内边距**：96px 0，桌面端左右 padding: 120px
- **区域标题**：font-size: 32px，字重700，颜色#0A1628，居中，下方64px
- **时间线布局**：垂直时间线，居中
  - 中轴线：2px宽度，#E8ECF2，从上到下贯穿
  - 每条目：左右交替排列（桌面端），奇数条目内容在左、节点在右；偶数条目节点在左、内容在右
  - 节点：24px圆形，填充#00D4AA，白色数字，box-shadow `0 0 12px rgba(0,212,170,0.4)`
  - 内容卡片：白色背景，圆角12px，padding: 28px 32px，max-width: 400px
    - 时间标签：font-size: 14px，字重700，颜色#00D4AA，下方8px
    - 里程碑标题：font-size: 16px，字重600，颜色#0A1628，下方0
  - 连接线：从节点到内容卡片的水平虚线，1px，rgba(0,212,170,0.3)
- **平板端（768px~1199px）**：所有条目统一左对齐，中轴线在左侧
- **手机端（<768px）**：左对齐，节点缩小至20px，字号微调
- **动效**：IntersectionObserver 触发，节点依次出现（scale 0→1，400ms spring），内容卡片淡入（opacity 0→1，translateX(±20px→0)），stagger 150ms

---

### 2.5 Credentials Section（资质荣誉）

- **背景**：`#F7F9FC`
- **内边距**：96px 0，桌面端左右 padding: 120px
- **区域标题**：font-size: 32px，字重700，颜色#0A1628，居中，下方64px
- **资质网格**：CSS Grid，`grid-template-columns: repeat(3, 1fr)`，gap: 24px，max-width: 1100px，居中
- **每张资质卡片**：
  - 背景：`#FFFFFF`
  - 圆角：12px
  - box-shadow：`shadow-card`
  - padding：32px
  - 内部布局：flex column，align-items: center
  - 图标区：48x48px，#00D4AA色，带背景圆形（rgba(0,212,170,0.1)），内放SVG图标
  - 资质名称：font-size: 16px，字重600，颜色#0A1628，居中，下方8px
  - 颁发机构：font-size: 13px，颜色#8A9BB0，居中，下方0
  - 年份标签：font-size: 12px，颜色#00D4AA，背景rgba(0,212,170,0.1)，padding: 2px 12px，圆角12px，margin-top: 12px
- **Hover效果**：`translateY(-6px)`，`shadow-card-hover`，图标区背景加深
- **动效**：IntersectionObserver 触发，stagger 0/100/200/300/400/500ms，opacity+translateY

---

### 2.6 Client Logo Section（客户Logo墙）

- **背景**：`#0A1628`
- **内边距**：96px 0，桌面端左右 padding: 120px
- **区域标题**：font-size: 32px，字重700，颜色#FFFFFF，居中，下方12px
- **副标题**：font-size: 16px，颜色rgba(255,255,255,0.6)，居中，下方56px
- **Logo网格**：CSS Grid，`grid-template-columns: repeat(5, 1fr)`，gap: 32px，max-width: 1000px，居中
  - **注意**：10家客户Logo，桌面5列正好2行；平板3+3+2+2列；手机2列
- **单个Logo**：
  - 默认：grayscale(100%)，opacity: 0.45
  - Hover：grayscale(0%)，opacity: 1，transition: all 300ms ease
  - 尺寸：自适应容器宽度，高度40px，object-fit: contain
  - 容器：无背景，padding: 8px，对齐方式居中
- **底部说明文字**：font-size: 14px，颜色rgba(255,255,255,0.4)，居中，下方0
- **动效**：Logo依次淡入，stagger 60ms

---

### 2.7 Bottom CTA Section

- **背景**：`#0A1628`（与Logo墙合并时共用区块，仅在Logo墙下方额外增加CTA间距）
- **内边距**：80px 0（Logo墙已在96px padding内含CTA，若独立则加此区块）
- **布局**：内容居中，max-width: 700px
- **主文案**：font-size: 32px，字重700，颜色#FFFFFF，下方12px
- **副文案**：font-size: 16px，颜色rgba(255,255,255,0.6)，下方40px
- **CTA按钮**：PrimaryButton（"与我们聊聊"）

---

## 3. 组件清单

| 组件名 | 说明 | 来源/新建 |
|--------|-----|---------|
| NavBar | 顶部导航栏 | 复用P0 |
| PrimaryButton | 主CTA按钮 | 复用P0 |
| Footer | 页脚 | 复用P0 |
| TeamCard | 团队成员卡片 | 新建 |
| TimelineNode | 时间线节点 | 新建 |
| TimelineItem | 时间线条目 | 新建 |
| CredentialCard | 资质荣誉卡片 | 新建 |
| ClientLogoItem | 客户Logo单项 | 新建 |

---

## 4. 动效汇总

| 区块 | 动画类型 | 触发 |
|------|---------|------|
| Hero Banner | fade+translateY 依次淡入 | 页面加载 |
| About Section | opacity+translateY | IntersectionObserver |
| TeamCard（依次） | opacity+translateY stagger | IntersectionObserver |
| TimelineItem（依次） | scale+opacity+translateX | IntersectionObserver |
| CredentialCard（依次） | opacity+translateY stagger | IntersectionObserver |
| ClientLogoItem（依次） | opacity stagger | IntersectionObserver |
| Bottom CTA | opacity+translateY | IntersectionObserver |

---

## 5. 响应式断点

| 断点 | Team Grid | Timeline | Credentials | Logos |
|------|-----------|---------|-------------|-------|
| ≥1200px | 5列 | 左右交替 | 3列 | 5列 |
| 768~1199px | 3列 | 左对齐 | 3列 | 3列 |
| <768px | 2列 | 左对齐 | 单列 | 2列 |

---

## 6. 与P0/P1主题一致性检查

- ✅ 深色Banner（Hero + Logo墙）：使用 `#0A1628` + 渐变装饰
- ✅ 浅色内容区：使用 `#FFFFFF` / `#F7F9FC`
- ✅ 强调色：`#00D4AA`（CTA、节点、hover高亮）
- ✅ 字体：Inter/PingFang SC/Microsoft YaHei
- ✅ 圆角：卡片12px、按钮8px
- ✅ 阴影：`shadow-card` / `shadow-card-hover`
- ✅ 动效：ease-out，IntersectionObserver触发
- ✅ 响应式：1200/768px断点
