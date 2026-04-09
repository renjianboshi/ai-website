# 多语言版本实现方案

> 版本：v1.0 | 日期：2026-04-10 | 状态：初稿
> 面向企业客户的展示型官网，支持简体中文（默认）、English、日文三语

---

## 1. 语种确定

| 语种 | 目标用户 | 优先级 | 简称 |
|------|---------|--------|------|
| 简体中文（Simplified Chinese） | 中国大陆 | P0 默认 | zh-CN |
| 英文（English） | 欧美、东南亚英文用户 | P0 | en |
| 日文（Japanese） | 日本市场 | P1 | ja |

**说明：**
- 官网默认语言为**简体中文（zh-CN）**，面向中国大陆企业客户
- **英文版（en）** 为第二优先，覆盖国际客户与出海企业需求
- **日文版（ja）** 为P1阶段补充，配合海外市场布局战略（参考发展历程里程碑：2025年Q2启动海外市场布局）

---

## 2. 多语言实现方案

### 2.1 技术架构

**推荐方案：URL路径区分（Sub-path Strategy）**

```
https://www.example.com/            → 中文版（默认）
https://www.example.com/en/         → 英文版
https://www.example.com/ja/         → 日文版
```

**替代方案（如有SEO需求，可扩展）：**
- 子域名方案：`https://en.example.com/` — 适合多语言SEO深度优化，后期可扩展

**内容管理方案：**
- 前端 i18n 框架：`vue-i18n`（Vue项目）或 `react-i18next`（React项目）
- 多语言资源文件格式：`JSON`，按语种命名目录
  ```
  /locales/
    zh-CN.json    # 简体中文
    en.json       # 英文
    ja.json       # 日文
  ```
- 翻译管理工具建议：`i18n-ally`（VSCode插件）或 `Crowdin`（团队协作翻译平台）

### 2.2 多语言切换交互

- **语言切换器**：位于 NavBar 右侧，Logo旁边，或 Footer 内
- **形式**：下拉选择框（显示当前语种名称，如"中文 / EN / 日本語"）
- **切换行为**：跳转到对应语种的 URL，保持当前页面路径一致
- **记忆行为**：通过 Cookie 或 LocalStorage 记录用户语言偏好，下次访问自动应用

### 2.3 多语言覆盖范围

| 内容类型 | 是否需要翻译 | 备注 |
|---------|------------|------|
| 导航栏链接文字 | ✅ | 首页/业务/案例/关于/联系 |
| 所有页面正文文案 | ✅ | Banner/能力/案例/CTA等 |
| 页面元数据（title/meta description） | ✅ | SEO必需 |
| 客户Logo墙图片 | ❌ | 本身无文字，如需翻译alt属性则标注 |
| 数字/年份/百分比 | ❌ | 阿拉伯数字，全球通用 |
| CTA按钮文案 | ✅ | 保留核心行为词，中英日差异化表达 |
| 页脚版权信息 | ✅ | 逐年更新，配合法律文本翻译 |

---

## 3. 各语种翻译对照表

### 3.1 全局导航

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| 首页 | 首页 | Home | ホーム |
| 业务 | 业务 | Services | サービス |
| 案例 | 案例 | Cases | 事例 |
| 关于我们 | 关于 | About | 会社概要 |
| 联系我们 | 联系 | Contact | お問い合わせ |
| 语言切换-当前 | 中文 | EN | 日本語 |
| 语言切换-其他1 | English | 中文 | 中文 |
| 语言切换-其他2 | 日本語 | 日本語 | English |

---

### 3.2 首页

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| Hero主标题 | AI驱动企业增长新引擎 | AI: The New Engine for Enterprise Growth | AIが企業の成長を牵引する |
| Hero副标题 | 重塑工业设计·产品规划·电商运营 | Reshaping Industrial Design · Product Planning · E-commerce Operations | 工業設計·商品企画·EC運営の再構築 |
| 主CTA | 预约方案演示 | Book a Demo | デモを予約する |
| 业务卡片1-标题 | AI+工业设计 | AI + Industrial Design | AI+工業設計 |
| 业务卡片2-标题 | AI+产品规划 | AI + Product Planning | AI+商品企画 |
| 业务卡片3-标题 | AI+电商运营 | AI + E-commerce Operations | AI+EC運営 |
| 数字亮点-指标1 | 累计服务企业客户 | Enterprise Clients Served | 累積サービス企業数 |
| 数字亮点-指标2 | 平均交付周期缩短 | Avg. Delivery Cycle Reduced | 平均納期短縮 |
| 数字亮点-指标3 | 客户续约率 | Client Renewal Rate | 顧客更新率 |
| 底部CTA | 立即咨询，获取专属方案 | Get a Customized Solution Now | カスタマイズプランを今すぐ相談 |

---

### 3.3 业务页通用

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| 面包屑格式 | 首页 > 业务 > [业务名] | Home > Services > [Service] | ホーム > サービス > [サービス名] |
| 能力拆解区标题 | 核心能力 | Core Capabilities | コア能力 |
| 痛点对照区标题 | 传统挑战 vs AI解决方案 | Traditional Challenges vs AI Solutions | 従来の課題 vs AIソリューション |
| 案例展示区标题 | 客户案例 | Customer Cases | 導入事例 |
| 工作流区标题 | AI如何介入 | How AI Steps In | AIの介入プロセス |
| CTA主按钮 | 预约咨询 | Book a Consultation | 相談を予約する |
| CTA次按钮 | 下载完整资料 | Download Full Overview | 資料をダウンロード |

---

### 3.4 案例中心

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| 页面标题 | 案例中心 | Customer Cases | 導入事例 |
| 页面副标题 | 真实客户 × 可量化成果 × 可复制的增长路径 | Real Clients · Quantifiable Results · Reproducible Growth | 実際の顧客 × 定量化可能な成果 × 再現可能な成長 |
| 筛选-行业 | 行业 | Industry | 業界 |
| 筛选-业务线 | 业务线 | Service Line | サービスライン |
| 筛选-全部清除 | 清除全部 | Clear All | すべてクリア |
| 空状态主文案 | 没有找到匹配的案例 | No matching cases found | 条件に合う事例が見つかりません |
| 空状态按钮 | 清除筛选条件 | Clear Filters | フィルターをクリア |
| 案例CTA | 查看详情 | View Details | 詳細を見る |

---

### 3.5 关于我们页

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| 页面标题 | 关于我们 | About Us | 会社概要 |
| 关于-小标题 | 我们是谁 | Who We Are | 私たちについて |
| 团队区标题 | 核心团队 | Our Team | コアチーム |
| 历程区标题 | 发展历程 | Our Journey | 沿革 |
| 资质区标题 | 资质与荣誉 | Credentials & Honors | 資格・表彰 |
| Logo墙标题 | 他们选择了我们 | Trusted By | 導入企業 |
| Logo墙副标题 | 已有127家企业选择我们 | 127+ enterprises have chosen us | 127社が私たち選ばています |
| 底部CTA标题 | 准备好和我们聊聊了吗？ | Ready to Talk? | まずはご相談ください |
| 底部CTA按钮 | 与我们聊聊 | Contact Us | お問い合わせ |

---

### 3.6 联系我们页

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| 页面标题 | 联系我们 | Contact Us | お問い合わせ |
| 引导语第一行 | 无论您处于数字化转型的哪个阶段 | Whatever stage of digital transformation you're at | デジタルトランスフォーメーションのどの段階であっても |
| 表单字段-姓名 | 姓名 | Name | お名前 |
| 表单字段-公司 | 公司名称 | Company | 会社名 |
| 表单字段-部门 | 所在部门 | Department | 部署 |
| 表单字段-职位 | 职位 | Title | 役職 |
| 表单字段-联系方式 | 手机号或邮箱 | Phone or Email | 電話番号またはメール |
| 表单字段-意向 | 感兴趣的业务 | Interested Service | 関心のあるサービス |
| 表单字段-留言 | 留言（选填） | Message (Optional) | メッセージ（任意） |
| 提交按钮 | 提交 | Submit | 送信 |
| 成功提示-标题 | 您的需求已收到 | Request Received | お問い合わせを受け付けました |
| 成功提示-正文 | 我们的顾问将在24小时内与您取得联系 | Our consultant will reach out within 24 hours | コンサルタントが24時間以内にご連絡いたします |

---

### 3.7 案例详情页（通用模板翻译）

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| 面包屑格式 | 首页 > 案例中心 > [行业] > [客户] | Home > Cases > [Industry] > [Client] | ホーム > 事例 > [業界] > [顧客] |
| Section-背景 | 客户背景 | Client Background | 顧客背景 |
| Section-挑战 | 核心挑战 | Key Challenges | コア課題 |
| Section-方案 | AI解决方案 | AI Solution | AIソリューション |
| Section-成果 | 量化成果 | Quantifiable Results | 定量化成果 |
| Section-证言 | 客户证言 | Client Testimonial | 顧客の声 |
| 指标前缀-合作前 | 合作前 | Before | 導入前 |
| 指标前缀-合作后 | 合作后 | After | 導入後 |
| CTA | 预约同款方案 Demo | Book a Similar Demo | 同様のデモを予約 |

---

### 3.8 Footer

| 元素 | zh-CN | en | ja |
|------|-------|----|----|
| 版权行 | © 2026 [公司名] 版权所有 | © 2026 [Company]. All rights reserved. | © 2026 [会社名] All Rights Reserved. |
| 隐私政策链接 | 隐私政策 | Privacy Policy | プライバシーポリシー |
| 服务条款链接 | 服务条款 | Terms of Service | 利用規約 |

---

## 4. 实施优先级

### P0 阶段（上线时同步完成）

1. **框架搭建**：配置 vue-i18n / react-i18next，zh-CN 为默认语言
2. **英文版（en）完整翻译**：首页 + 业务页 + 案例中心 + 关于我们 + 联系我们 + 页脚
3. **URL路由配置**：`/`, `/en/` 两套路由
4. **语言切换器组件**：NavBar 内置下拉切换
5. **SEO meta标签**：每页各语种独立 title / description

### P1 阶段（海外市场启动时上线）

1. **日文版（ja）完整翻译**：翻译量同英文版
2. **日文URL路由**：`/ja/`
3. **日语本地化优化**：日期格式、电话号码格式、货币格式适配
4. **日本本地化测试**：在日本常用浏览器（Chrome/Safari iOS）验证显示效果

---

## 5. 翻译质量注意事项

- **专业术语一致性**：AI相关术语（如"工业设计"、"产品规划"、"电商运营"）需在翻译前建立术语表，三语统一
- **长度适配**：英文字符通常比中文长30-50%，CTA按钮、日文文字需预留足够宽度空间
- **正式/非正式语气**：英文用正式语气（面向企业客户），日文用敬语体系（ます/です）
- **文化适配**：日文版需注意日本企业客户对"案例"一词偏好「導入事例」而非直译
- **图片Alt文本**：所有装饰性图片提供三语alt属性，用于SEO和可访问性
