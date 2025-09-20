# SiteFlow SEO技术要求规则

## 核心SEO原则

### 关键词优化策略
1. **一个关键词一个域名**
   - 主域名 = 目标关键词
   - 举全站之力优化核心关键词
   - 避免关键词竞食

2. **哥飞六字真言：分门别类罗列**
   - 首页：核心关键词介绍
   - 分类页：按国家/地区/用途分类
   - 详情页：深度解释相关概念
   - 工具页：提供实际功能价值

## 页面级SEO要求

### Title标签规范
```text
格式：[核心关键词] - [功能描述] | [品牌名]
长度：50-60字符（英文）
示例：Phone Number Generator - Free Online Tool | ToolSite
```

### Meta Description规范
```bash
长度：150-160字符
包含：核心关键词 + 功能价值 + CTA
示例：Generate random phone numbers for testing purposes. Free, fast, and easy to use. Support multiple countries. Try now!
```

### H标签层次结构
```html
<h1>主关键词（页面唯一）</h1>
<h2>功能特性/国家分类</h2>
<h3>具体功能点/子分类</h3>
<h4>详细说明</h4>
```

### 内部链接策略
1. **首页链接密度**
   - 国家页面链接：10-20个主要国家
   - 相关工具链接：3-5个
   - 功能分类链接：5-10个

2. **锚文本优化**
   - 使用目标关键词作为锚文本
   - 变化锚文本形式（完全匹配/部分匹配/品牌词）
   - 避免过度优化

## 技术SEO配置

### 必需文件配置
1. **robots.txt**
```text
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /private/

Sitemap: https://yourdomain.com/sitemap.xml
```

2. **sitemap.xml要求**
   - 包含所有重要页面
   - 设置合理的changefreq和priority
   - 限制每个sitemap文件50,000个URL

3. **Canonical标签**
   - 每页设置rel="canonical"
   - 避免重复内容问题
   - 多语言站点正确配置

### 结构化数据要求
1. **WebApplication Schema**（工具站必需）
```json
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "name": "工具名称",
  "description": "工具描述",
  "url": "工具URL",
  "applicationCategory": "UtilityApplication",
  "operatingSystem": "Any",
  "offers": {
    "@type": "Offer",
    "price": "0",
    "priceCurrency": "USD"
  }
}
```

2. **FAQ Schema**（FAQ页面）
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "问题",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "答案"
      }
    }
  ]
}
```

3. **BreadcrumbList Schema**
```json
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    {
      "@type": "ListItem",
      "position": 1,
      "name": "Home",
      "item": "https://example.com/"
    },
    {
      "@type": "ListItem",
      "position": 2,
      "name": "Tools",
      "item": "https://example.com/tools"
    }
  ]
}
```

## 多语言SEO要求

### hreflang配置
```html
<link rel="alternate" hreflang="en" href="https://example.com/">
<link rel="alternate" hreflang="es" href="https://example.com/es/">
<link rel="alternate" hreflang="fr" href="https://example.com/fr/">
<link rel="alternate" hreflang="de" href="https://example.com/de/">
<link rel="alternate" hreflang="x-default" href="https://example.com/">
```

### URL结构策略
1. **子目录模式**（推荐）
   - `example.com/` (英文默认)
   - `example.com/es/` (西班牙语)
   - `example.com/fr/` (法语)

2. **子域名模式**
   - `en.example.com/`
   - `es.example.com/`
   - `fr.example.com/`

### 语言内容要求
- 每种语言的内容必须完整翻译
- 避免机器翻译，确保内容质量
- 本地化关键词研究
- 文化适应性调整

## 页面性能SEO

### Core Web Vitals要求
1. **LCP (Largest Contentful Paint)**
   - 目标：≤2.5秒
   - 优化：图片压缩、CDN、关键CSS内联

2. **FID (First Input Delay)**
   - 目标：≤100毫秒
   - 优化：减少JavaScript执行时间

3. **CLS (Cumulative Layout Shift)**
   - 目标：≤0.1
   - 优化：预设图片尺寸、避免动态内容插入

### 移动端优化
- 响应式设计必需
- 触摸目标≥44px
- 文本无需缩放即可阅读
- 避免水平滚动

## 内容SEO策略

### 内容创建原则
1. **E-A-T原则**
   - Expertise：展示专业知识
   - Authoritativeness：建立权威性
   - Trustworthiness：提供可信内容

2. **用户意图匹配**
   - 分析搜索意图（信息/交易/导航/工具）
   - 提供匹配的内容格式
   - 满足用户完整需求

### 内容更新策略
- 定期更新核心页面内容
- 添加相关FAQ内容
- 扩展相关工具功能
- 保持内容时效性

## 技术监控要求

### 必需监控指标
1. **索引状态**
   - Google Search Console监控
   - 页面索引率 >95%
   - 无严重抓取错误

2. **排名监控**
   - 核心关键词排名跟踪
   - 长尾词表现监控
   - 竞争对手排名对比

3. **技术健康度**
   - 404错误监控
   - 页面加载速度监控
   - 移动可用性检查

### 报告频率
- 每周：排名和流量报告
- 每月：技术SEO审计
- 每季度：策略效果评估

**关键原则：SEO不是一次性工作，需要持续优化和监控**
