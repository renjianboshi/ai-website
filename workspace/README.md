# AI 官网建设项目

> 官网建设项目，包含三大业务板块：AI+工业设计 / AI+产品规划 / AI+电商运营

## 项目结构

```
workspace/projects/website-build/
├── content/           ← 全部页面文案
│   ├── p0-copy.md          # 首页 + 产品规划 + 联系页
│   ├── p1-copy.md          # 工业设计 + 电商运营 + 案例中心
│   ├── about-us.md         # 关于我们
│   ├── case-detail-template.md  # 案例详情模板
│   └── multi-language-plan.md   # 多语言方案
├── design/            ← 设计规格 + 设计稿
│   ├── designer.md           # 视觉风格定义
│   ├── p0-design-spec.md     # P0设计规格
│   ├── p1-design-spec.md     # P1设计规格
│   ├── about-us-design-spec.md # 关于我们设计规格
│   └── mockup-homepage/      # 首页4张设计稿图片
│   └── mockup-pages/         # 其他页面设计稿
├── preview/           ← HTML原型（可直接浏览器打开）
│   ├── index.html             # 首页
│   ├── industrial-design.html # AI+工业设计
│   ├── contact.html          # 联系我们
│   ├── case-detail.html      # 案例详情
│   └── about-us.html         # 关于我们
├── tech/
│   └── technical-plan.md     # 技术实现方案
└── brief/
    └── product-manager.md     # 产品规划Brief

```

## 技术方案

- **框架**：Next.js 14+ / TypeScript / Tailwind CSS
- **部署**：Vercel（CI/CD + Edge CDN）
- **内容管理**：飞书云文档
- **P0工期**：约4周

## 设计规范

- 主色：#0A1628（深邃藏蓝）
- 强调色：#00D4AA（科技青绿）
- 字体：思源黑体 + Inter
- 主题：深色Hero首屏 + 浅色内容区

## 飞书文档

完整规划方案：https://www.feishu.cn/docx/CRMgdbLkHo58lSxj3EYcziqCnSd
