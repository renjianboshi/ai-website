# 官网建设项目 · 技术实现方案

> 版本：v1.0
> 日期：2026-04-10
> 作者：技术规划小组

---

## 1. 技术栈推荐方案

### 方案A：传统 CMS 方案（WordPress）

| 项目 | 内容 |
|------|------|
| **核心技术组件** | WordPress 核心 + PHP 8.x + MySQL 8.x + Nginx + 主题/插件生态 |
| **适合场景** | 预算有限、技术团队偏后端、无需深度定制化交互 |
| **开发周期估算** | 3~4 周（主题定制 + 插件配置 + 内容迁移） |
| **维护成本** | 低（插件自动更新、主题市场成熟），但 PHP/WordPress 人才逐年减少 |
| **推荐度** | ⭐⭐☆☆☆ |

**优点：**生态丰富、上手快、有大量免费插件、后台开箱即用  
**缺点：**性能一般、安全漏洞多、定制化上限低、现代交互实现困难、不适合 AI 相关业务的科技感展示

---

### 方案B：现代前端框架（Next.js + 静态生成）【推荐】

| 项目 | 内容 |
|------|------|
| **核心技术组件** | Next.js 14+（App Router）+ TypeScript + Tailwind CSS + Shadcn/UI + React Email + Node.js API Routes |
| **内容层** | Markdown / MDX 或接入飞书文档 API |
| **部署** | Vercel / Cloudflare Pages + CDN |
| **适合场景** | 对品牌形象有要求、需要科技感展示、AI 业务内容更新频率中等（周级） |
| **开发周期估算** | P0 阶段 3~4 周；全站 6~8 周 |
| **维护成本** | 中低（静态生成意味着无需服务器端渲染成本，内容更新可通过 CMS API 或 Git 工作流） |
| **推荐度** | ⭐⭐⭐⭐⭐ |

**优点：**
- 静态生成（SSG）+ ISR 支持，首屏加载快、SEO 友好
- 与 AI 业务的技术形象高度匹配
- 可对接飞书文档 API 实现"飞书编辑、网页同步"
- Vercel 免费额度充足，CI/CD 自动部署
- 团队技术栈现代化，人才充足

**缺点：**需要一定前端能力；完全动态内容（如实时价格）需额外接入 API

---

### 方案C：低代码 / SAAS 方案（Webflow / 飞书文档嵌入）

| 项目 | 内容 |
|------|------|
| **核心技术组件** | Webflow（设计+托管）或 飞书云文档 + 嵌入方案 |
| **适合场景** | 极度追求上线速度、预算极低、内容由非技术人员频繁更新 |
| **开发周期估算** | 1~2 周 |
| **维护成本** | 低，但受制于平台约束 |
| **推荐度** | ⭐⭐⭐☆☆ |

**优点：**设计工具可视化、上线快、非技术可编辑  
**缺点：**品牌定制化受限、嵌入方案用户体验割裂、SEO 控制力弱、不适合长期品牌建设

---

### 方案对比汇总

| 维度 | 方案A WordPress | 方案B Next.js | 方案C 低代码 |
|------|----------------|---------------|-------------|
| 开发速度 | ★★★☆☆ | ★★★☆☆ | ★★★★★ |
| 定制化上限 | ★★☆☆☆ | ★★★★★ | ★★☆☆☆ |
| SEO 友好度 | ★★★☆☆ | ★★★★★ | ★★☆☆☆ |
| 性能 | ★★☆☆☆ | ★★★★★ | ★★★☆☆ |
| 维护成本 | ★★☆☆☆ | ★★★★☆ | ★★★★★ |
| 品牌形象匹配 | ★★☆☆☆ | ★★★★★ | ★★★☆☆ |
| **综合推荐** | ❌ 不推荐 | ✅ **强烈推荐** | ⚠️ 过渡期可选 |

> **结论：首选方案B（Next.js + SSG），中期可考虑飞书文档作为内容管理层。**

---

## 2. 域名与托管建议

### 域名注册

| 项目 | 建议 |
|------|------|
| **注册商** | 阿里云（万网）/ 腾讯云 / Cloudflare |
| **建议年限** | 至少 3 年，建议 5 年（有利于 SEO） |
| **域名类型** | `.com` 主流选择；国内业务可备 `.cn` |
| **命名建议** | 简短、品牌关联强，避免数字和连字符 |

### CDN / 主机推荐

| 方案 | 推荐 | 说明 |
|------|------|------|
| **首选（Next.js 静态）** | **Vercel** 或 **Cloudflare Pages** | 免费额度充足、CI/CD 集成、自动 HTTPS |
| **国内加速** | **阿里云 OSS + CDN** 或 **腾讯云 COS + CDN** | 国内访问更快，需备案 |
| **传统服务器** | 阿里云 ECS / 腾讯云 CVM + Nginx | 仅当有动态 API 需求时考虑 |

> 建议：国内外分开的域名策略，或使用 Cloudflare 代理同时覆盖国内外访问。

### HTTPS 配置

- **自动配置：** Vercel / Cloudflare Pages 默认提供免费 SSL 证书（Let's Encrypt）
- **HSTS：** 生产环境建议开启 Strict-Transport-Security 头
- **证书管理：** 使用 ACME 协议自动续期，无需手动操作

### 邮件服务（表单提交）

| 服务 | 说明 |
|------|------|
| **Resend** | 开发者友好，SDK 简单，免费额度充足（100 封/天），建议首选 |
| **SendGrid** | 企业级，稳定，API 完善，免费额度 100 封/天 |
| **Mailgun** | 适合批量邮件，有免费试用 |
| **阿里云邮件推送** | 国内合规，有免费额度 |

> **推荐：Resend（开发体验好）+ 飞书机器人通知（留资表单到达后推送到内部群）**

---

## 3. 内容管理系统

### 是否需要后台 CMS？

**答案：需要，但不必是传统意义上的后台。**

对于三大业务（AI+工业设计/产品规划/电商运营）的内容更新需求，内容更新频率预计为**周级**，不需要高频实时更新。因此：

### 推荐方案：飞书文档 + 静态生成

| 内容类型 | 管理方式 |
|---------|---------|
| 业务介绍页（AI+工业设计等） | **飞书云文档**（市场/产品文案，团队直接编辑） |
| 案例/新闻动态 | **Git 工作流**（Markdown 文件，提交后自动部署） |
| 联系方式、公司信息 | **Next.js 配置文件**（或飞书多维表格） |
| 未来高频更新需求 | **飞书多维表格**作为轻量 CMS，数据通过 API 注入页面 |

### 实施方式

1. 飞书文档通过 **开放平台 API** 获取内容块
2. 在 Next.js 构建阶段（`getStaticProps` / `generateStaticParams`）拉取文档内容
3. 生成静态 HTML，实现"飞书编辑 → 自动同步到官网"
4. 无需为运营团队额外搭建后台

---

## 4. SEO 基础配置清单

### Meta 标签规范

```html
<!-- 每页必须包含 -->
<title>{页面标题} | {品牌名}</title>
<meta name="description" content="{页面描述，150字符以内}" />
<meta name="keywords" content="{关键词}" />
<link rel="canonical" href="https://{域名}/{路径}" />

<!-- Open Graph（社交分享） -->
<meta property="og:title" content="{标题}" />
<meta property="og:description" content="{描述}" />
<meta property="og:image" content="{封面图 URL}" />
<meta property="og:url" content="{页面 URL}" />
<meta property="og:type" content="website" />

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image" />
```

### 站点地图

```bash
# Next.js 推荐使用 next-sitemap
# 生成：npx next-sitemap
# 输出：sitemap.xml + sitemap-0.xml（如内容过多自动分片）
```

自动提交到 Google Search Console 和 Bing Webmaster Tools。

### robots.txt

```
User-agent: *
Allow: /
Disallow: /api/
Disallow: /_next/

Sitemap: https://{域名}/sitemap.xml
```

### 结构化数据建议

```json
// Organization（首页）
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "{品牌名}",
  "url": "https://{域名}",
  "logo": "https://{域名}/logo.png",
  "sameAs": [
    "https://github.com/xxx",
    "https://www.linkedin.com/company/xxx"
  ]
}

// Service（业务页）
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "AI+工业设计",
  "description": "...",
  "provider": { "@type": "Organization", "name": "{品牌名}" }
}

// ContactPage（联系页）
{
  "@context": "https://schema.org",
  "@type": "ContactPage",
  "url": "https://{域名}/contact"
}
```

使用 [Google Rich Results Test](https://search.google.com/test/rich-results) 验证。

---

## 5. 开发里程碑建议

### P0 阶段（首页 + 1 业务页 + 联系页）

| 阶段 | 内容 | 工期 |
|------|------|------|
| **Week 1** | 项目初始化：Next.js 脚手架 + TypeScript + Tailwind + CI/CD 部署到 Vercel；域名解析 + HTTPS；基础布局组件（Header/Footer/Nav）；响应式基础框架 | 5 天 |
| **Week 2** | 首页开发：首屏 Banner（AI 科技感）+ 三大业务介绍 + 核心优势 + 客户/案例展示 + Footer；联系页表单（Resend 集成） | 5 天 |
| **Week 3** | 业务页开发：选取第一条业务线（如"AI+工业设计"）完整页；飞书文档 API 集成；SEO 基础配置（Meta + Sitemap + robots.txt + Schema）；测试（移动端 + 多浏览器） | 5 天 |
| **Week 4** | 内部测试 + Bug 修复 + 上线准备：域名切换 + 全站 HTTPS 验证 + Google Search Console 提交 + 流量监控初始化 | 3 天 |

> **P0 阶段总工期：约 4 周（20 个工作日）**

### P1 阶段（后续扩展）

| 页面/功能 | 工期 |
|---------|------|
| 剩余两条业务页 | 各 3~5 天 |
| 案例/动态列表页 | 3~5 天 |
| 客户/合作伙伴页面 | 2~3 天 |
| 飞书多维表格 CMS 集成（留资管理） | 3~5 天 |
| 在线客服（IM）集成 | 2~3 天 |
| 正式上线 + 全站 SEO 优化 | 3~5 天 |

> **P1 阶段总工期：约 4~5 周**

---

## 6. 第三方服务推荐

### 表单收集（留资）

| 服务 | 推荐度 | 说明 |
|------|--------|------|
| **Resend** | ⭐⭐⭐⭐⭐ | 邮件通知首选，API 友好，免费 100 封/天 |
| **Formspree** | ⭐⭐⭐⭐ | 纯前端集成，无需后端，付费版支持多表单 |
| **Basin** | ⭐⭐⭐ | 简单表单，后台查看，付费计划 |
| **Getwaitlist** | ⭐⭐⭐ | 专门做留资，可做等待列表 |

> 留资数据建议同步存入 **飞书多维表格**，方便销售/运营团队跟进。

### 数据分析（流量统计）

| 服务 | 推荐度 | 说明 |
|------|--------|------|
| **Google Analytics 4 (GA4)** | ⭐⭐⭐⭐⭐ | 免费、标配，事件跟踪强，建议首选 |
| **Plausible** | ⭐⭐⭐⭐ | 隐私友好（GDPR）、轻量、无 Cookie，需付费 |
| **Umami** | ⭐⭐⭐⭐ | 开源自部署，数据完全自主，免费 |
| **百度统计** | ⭐⭐⭐⭐ | 国内合规必备（与 GA4 互补） |

> **建议：GA4 + 百度统计双轨配置，兼顾全球数据与国内合规。**

### 客服 / IM（即时咨询）

| 服务 | 推荐度 | 说明 |
|------|--------|------|
| **Intercom** | ⭐⭐⭐⭐ | 企业级、功能全、AI Bot、CRM 集成，付费 |
| **Crisp** | ⭐⭐⭐⭐ | 免费版功能强，支持 Chatbot，多语言 |
| **Tidio** | ⭐⭐⭐ | AI Chatbot + 邮件营销，入门友好 |
| **自家飞书机器人** | ⭐⭐⭐⭐ | 如已有飞书组织，内部使用零成本，体验好 |

> **B2B 官网建议：早期使用飞书机器人作为客服入口（留资表单 + 机器人自动回复），后期升级到 Intercom。**

### CDN

| 服务 | 推荐度 | 说明 |
|------|--------|------|
| **Cloudflare** | ⭐⭐⭐⭐⭐ | 免费额度充足、全球覆盖、安全防护（DDoS/WAF）、国内可用 |
| **Vercel Edge Network** | ⭐⭐⭐⭐⭐ | 随 Next.js 部署自动启用，全球 CDN，免费 |
| **阿里云 CDN** | ⭐⭐⭐⭐ | 国内访问快，需备案，配合阿里云 OSS 使用 |
| **腾讯云 CDN** | ⭐⭐⭐⭐ | 同上，与腾讯云生态集成好 |

> **推荐：Vercel（或 Cloudflare Pages）作为首选，Next.js 天然与边缘网络集成。**

---

## 附录：推荐技术栈总览

```
技术栈：Next.js 14+ / TypeScript / Tailwind CSS
部署：Vercel（CI/CD + Edge CDN）
内容管理：飞书云文档 + Git Markdown
邮件：Resend
域名：Cloudflare Registrar
DNS：Cloudflare
CDN：Vercel Edge / Cloudflare
分析：GA4 + 百度统计
客服：飞书机器人（内部）/ Crisp 或 Intercom（对外）
表单留资：Resend → 飞书多维表格
HTTPS：自动（Vercel / Cloudflare）
```

---

*本文档为技术规划初稿，具体实现前建议与技术团队进行方案评审会议确认。*
