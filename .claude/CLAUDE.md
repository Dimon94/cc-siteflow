# 出海网站开发工作流 - SiteFlow

## 项目概述

这是一个专门用于出海网站开发的完整工作流体系，从关键词研究到网站盈利的端到端解决方案。

## 核心命令

### 主要工作流命令

#### `/siteflow-new "SITE-ID|KEYWORD|DATA_SOURCE|TARGET_MARKET|REVENUE_GOAL"`
启动新的出海网站完整工作流
- **格式**: SITE-ID必须为 SITE-XXX 格式
- **示例**: `/siteflow-new "SITE-001|phone number generator|semrush_export.csv|US|$1000"`
- **执行**: 按8个阶段顺序执行，各阶段会提示用户提供必需信息

**🚨 命令参数说明**:
1. **SITE-ID**: 项目标识符 (SITE-XXX格式)
2. **KEYWORD**: 主目标关键词
3. **DATA_SOURCE**: Semrush/Ahrefs数据源
4. **TARGET_MARKET**: 目标市场 (US/UK/CA/AU/EU等)
5. **REVENUE_GOAL**: 月收入目标 ($500/$1000/$5000等)

**🚨 数据源必需要求**
用户必须提供以下任一数据源:
1. **Semrush导出CSV** - 包含Keyword,Volume,KD,CPC字段
2. **Ahrefs导出数据** - 包含关键词竞争度和搜索量
3. **分享链接** - Semrush/Ahrefs的数据分享URL
4. **手动整理表格** - 最低包含Keyword|Volume|KD|CPC字段

**📋 用户数据收集清单**
启动项目后，各阶段将提示用户提供：

**阶段1-2 (研究分析)**:
- 竞品网站列表 (3-5个主要竞品)
- 用户画像偏好 (B2B/B2C/工具用户)
- Google Trends截图或趋势描述

**阶段3-4 (开发设计)**:
- 域名选择或偏好 (已注册或待注册)
- 品牌名称和Logo (或设计偏好)
- 色彩方案和技术栈偏好

**阶段5-6 (SEO部署)**:
- Vercel账户访问权限
- Cloudflare账户信息
- Google Search Console验证权限
- 域名DNS配置权限

**阶段7-8 (变现增长)**:
- Google Adsense账户 (或申请协助)
- 税务和银行收款信息
- 联系邮箱和社交媒体账户

**拒绝执行条件**:
- 无数据源的纯种子词请求
- 要求"帮我找关键词"的请求
- 任何基于估算数据的分析
- 缺少目标市场和收入目标的模糊请求

#### `/siteflow-status "SITE-ID"`
查看项目详细状态和进展
- **功能**: 显示各阶段完成情况、当前任务、风险提示
- **输出**: 项目状态总览、下一步建议、执行清单

## 完整工作流 (8个阶段)

### 阶段1: 市场研究 (RESEARCH)
- **目标**: 验证关键词机会，分析竞争格局
- **执行代理**: keyword-researcher
- **数据要求**: 用户必须提供Semrush/Ahrefs真实数据源
- **输出**: 关键词分析报告、竞品分析报告
- **质量关卡**: 至少5个A级关键词，避坑检测通过，基于真实工具数据

**📋 用户协助清单**:
- ✅ **已提供**: SEO工具数据 (命令启动时)
- 🔄 **需协助**: Google Trends截图或趋势描述
- 🔄 **需提供**: 3-5个主要竞品网站URL
- 🔄 **需确认**: 用户画像偏好 (B2B/B2C/工具用户等)

### 阶段2: 需求分析 (REQUIREMENTS)
- **目标**: 将市场研究转化为产品需求文档
- **执行代理**: prd-writer
- **输出**: PRD文档
- **质量关卡**: 用户故事符合INVEST原则，技术要求明确

**📋 用户协助清单**:
- ✅ **已提供**: 市场研究数据 (来自阶段1)
- 🔄 **需确认**: 功能优先级排序
- 🔄 **需提供**: 特殊业务需求或合规要求

### 阶段3: 技术规划 (PLANNING)
- **目标**: 将PRD分解为可执行任务
- **执行代理**: planner
- **输出**: EPIC文档、TASK分解
- **质量关卡**: 任务≤1天，依赖关系清晰

**📋 用户协助清单**:
- ✅ **已提供**: PRD文档 (来自阶段2)
- 🔄 **需确认**: 技术栈偏好 (React/Vue/Vanilla等)
- 🔄 **需提供**: 开发时间限制或里程碑要求

### 阶段4: 网站开发 (DEVELOPMENT)
- **目标**: 开发高质量SEO友好网站
- **执行模式**: 主代理 + site-architect参考
- **输出**: 完整网站代码
- **质量关卡**: PageSpeed≥90分，SEO配置完整

**📋 用户协助清单**:
- ✅ **已提供**: 技术规划 (来自阶段3)
- 🔄 **需提供**: 域名选择 (已注册或注册偏好)
- 🔄 **需提供**: 品牌名称和Logo (或设计偏好描述)
- 🔄 **需确认**: 色彩方案和UI风格偏好
- 🔄 **需提供**: 联系信息 (About页面、Footer等)

### 阶段5: SEO优化 (SEO_OPTIMIZATION)
- **目标**: 全面SEO配置和优化
- **执行代理**: seo-monetization-analyst
- **输出**: SEO审计报告、优化方案
- **质量关卡**: SEO评分≥85分，技术配置完整

**📋 用户协助清单**:
- ✅ **已提供**: 网站代码 (来自阶段4)
- 🔄 **需提供**: Google Search Console访问权限
- 🔄 **需提供**: Google Analytics账户信息
- 🔄 **需确认**: SEO策略偏好 (保守/激进)

### 阶段6: 部署上线 (DEPLOYMENT)
- **目标**: 网站安全部署并配置监控
- **执行模式**: 主代理
- **输出**: 线上运行网站
- **质量关卡**: HTTPS正常，监控配置完成

**📋 用户协助清单**:
- ✅ **已提供**: SEO优化代码 (来自阶段5)
- 🔄 **需提供**: Vercel账户访问权限或API密钥
- 🔄 **需提供**: Cloudflare账户信息 (可选)
- 🔄 **需配置**: 域名DNS设置权限
- 🔄 **需验证**: 域名所有权验证

### 阶段7: 变现配置 (MONETIZATION)
- **目标**: 配置Adsense和变现策略
- **执行代理**: seo-monetization-analyst
- **输出**: 变现分析报告、广告配置
- **质量关卡**: Adsense申请完成，合规检查通过

**📋 用户协助清单**:
- ✅ **已提供**: 线上网站 (来自阶段6)
- 🔄 **需提供**: Google Adsense账户 (或协助申请)
- 🔄 **需提供**: 税务信息 (个人/公司税务身份)
- 🔄 **需提供**: 银行收款信息 (用于Adsense付款)
- 🔄 **需确认**: 变现策略偏好 (广告密度、类型等)

### 阶段8: 增长优化 (GROWTH)
- **目标**: 外链建设和持续优化
- **执行代理**: seo-monetization-analyst
- **输出**: 外链建设计划、增长报告
- **质量关卡**: 获得10个高质量外链，排名进入前50

**📋 用户协助清单**:
- ✅ **已提供**: 变现配置 (来自阶段7)
- 🔄 **需提供**: 联系邮箱 (用于外链建设沟通)
- 🔄 **需提供**: 社交媒体账户信息 (可选)
- 🔄 **需确认**: 外链建设预算和策略偏好
- 🔄 **需监控**: 定期提供流量和收入数据反馈

## 专业代理体系

### 研究型代理 (输出.md报告)

#### keyword-researcher
- **职责**: 关键词挖掘、KDRoI计算、避坑检测
- **核心功能**:
  - Semrush/Ahrefs关键词扩展
  - 季节词、直达答案、视频墙检测
  - 竞品SERP分析
  - KDRoI排序 (Volume×CPC÷KD)

#### seo-monetization-analyst
- **职责**: SEO审计、变现分析、外链策略
- **核心功能**:
  - 技术SEO全面检查
  - 高CPC词汇挖掘
  - Adsense优化策略
  - 外链机会分析

### 开发型代理 (复用现有)
- **prd-writer**: 需求文档编写
- **planner**: 任务分解规划
- **主代理**: 负责所有代码实现

## 项目文档结构

### 统一存储路径: `.claude/docs/siteflow/`

```
.claude/docs/siteflow/
├── SITE-001/                   # 项目ID
│   ├── project-status.md       # 项目状态跟踪
│   ├── research/               # 研究报告
│   │   ├── keyword-analysis-[keyword]-[date].md
│   │   ├── competitor-analysis-[keyword]-[date].md
│   │   ├── seo-audit-[domain]-[date].md
│   │   └── monetization-analysis-[domain]-[date].md
│   ├── requirements/           # 需求文档
│   │   ├── PRD.md
│   │   ├── EPIC.md
│   │   └── tasks/
│   │       ├── TASK_001.md
│   │       └── TASK_002.md
│   ├── development/            # 开发文档
│   │   ├── deployment-guide.md
│   │   ├── technical-specs.md
│   │   ├── seo-optimization-plan.md
│   │   └── ads-configuration-guide.md
│   ├── monitoring/             # 运营数据
│   │   ├── analytics-reports/
│   │   ├── seo-tracking/
│   │   └── revenue-reports/
│   └── logs/                   # 执行日志
│       └── workflow-execution.log
├── SITE-002/                   # 其他项目
```

## 关键规则文件

### 工作流编排规则
- **`.claude/rules/siteflow-orchestrator.md`** - 主工作流编排规则
  - 8阶段执行顺序和质量关卡
  - 代理协调机制
  - 项目状态管理

### 质量标准规则
- **`.claude/rules/siteflow-quality-standards.md`** - 全面质量标准
  - 关键词研究质量要求
  - 网站开发技术标准
  - 内容质量规范
  - 部署验收标准

### SEO技术规则
- **`.claude/rules/siteflow-seo-requirements.md`** - SEO技术要求
  - 关键词优化策略 (一词一域名)
  - 页面级SEO规范
  - 技术SEO配置
  - 多语言SEO要求

### 变现合规规则
- **`.claude/rules/siteflow-monetization-compliance.md`** - 变现合规要求
  - Google Adsense合规标准
  - 内容合规禁止项
  - 广告配置最佳实践
  - 高CPC关键词策略

## 关键注意事项

### 🚨 数据源完整性要求
**在任何关键词分析前，必须确保:**
1. **真实性**: 数据来自Semrush/Ahrefs付费工具
2. **完整性**: 包含Keyword, Volume, KD, CPC所有字段
3. **时效性**: 数据导出时间不超过30天
4. **样本量**: 至少20个相关关键词数据

### 避坑机制 (基于真实数据检查)
1. **季节词陷阱**: 结合Google Trends验证搜索趋势稳定性
2. **直达答案陷阱**: WebSearch验证Featured Snippet情况
3. **视频墙陷阱**: SERP分析前5位内容类型
4. **品牌词陷阱**: 过滤包含竞争对手品牌的关键词
5. **数据陷阱**: 拒绝KD或Volume明显异常的数据

### KDRoI计算公式 (基于真实数据)
```
KDRoI = (Monthly Volume × CPC) ÷ KD
数据源: 必须使用Semrush/Ahrefs提供的准确数值
特殊处理: KD=0时使用KD=1避免除零错误
验证: 计算结果需要与工具显示的竞争度一致性检查
```

### 优先级分类标准
- **A级**: KDRoI > 100，立即执行
- **B级**: KDRoI 50-100，优先考虑
- **C级**: KDRoI < 50，低优先级

### 变现关键指标
- **目标月收入**: >$500
- **CPC要求**: >$0.5有变现价值
- **PageSpeed**: 必须≥90分
- **SEO评分**: 必须≥85分

### 合规红线 (严禁触碰)
- 成人、暴力、非法内容
- 版权侵权内容
- 医疗建议、金融投资建议
- 未经证实的健康声明

## 技术栈要求

### 默认技术栈
- **前端**: HTML5 + CSS3 + Vanilla JavaScript
- **部署**: Vercel + Cloudflare
- **分析**: Google Search Console + Google Analytics
- **变现**: Google Adsense
- **监控**: PageSpeed Insights + 自定义监控

### 性能要求
- **Core Web Vitals**: LCP≤2.5s, FID≤100ms, CLS≤0.1
- **移动友好性**: 100%通过Google测试
- **压缩**: 图片WebP格式，代码Gzip压缩
- **缓存**: CDN缓存策略优化

## 执行原则

### 严格按阶段执行
1. **不可跳过质量关卡** - 每阶段必须验收通过
2. **数据驱动决策** - 所有决策基于分析数据
3. **质量优先原则** - 宁可延期不降标准
4. **快速迭代目标** - 30天内MVP上线

### 风险管理
- **关键词风险**: 实时监控竞争度变化
- **技术风险**: 提前识别开发难点
- **合规风险**: 严格遵循Adsense政策
- **时间风险**: 合理设置缓冲时间

## 成功指标

### 技术指标
- PageSpeed Insights ≥90分
- SEO审计评分 ≥85分
- 移动友好性 100%
- Core Web Vitals 全绿

### 业务指标
- 目标关键词排名进入前20位
- 月自然流量 >10,000 UV
- 月广告收入 >$500
- ROI >300%

## 快速开始

### 启动前准备清单 📋
**在执行 `/siteflow-new` 前，请确保准备好：**

1. **🔑 SEO工具数据** (必需)
   - Semrush或Ahrefs导出的关键词CSV
   - 或工具分享链接
   - 包含 Keyword|Volume|KD|CPC 字段

2. **🌍 市场信息** (必需)
   - 目标市场：US/UK/CA/AU/EU等
   - 月收入目标：$500/$1000/$5000等
   - 主要竞品网站列表 (3-5个)

3. **🔐 账户权限** (部署时需要)
   - Vercel账户 (用于网站部署)
   - 域名注册商访问权限
   - Google账户 (Search Console, Analytics, Adsense)

4. **🎨 品牌资产** (开发时需要)
   - 域名选择或偏好
   - 品牌名称和Logo (或设计偏好)
   - 联系信息和公司资料

### 执行步骤
1. **启动项目**: `/siteflow-new "SITE-001|your-keyword|data-source|US|$1000"`
2. **跟踪进度**: `/siteflow-status "SITE-001"`
3. **按阶段执行**: 严格遵循8阶段流程，响应各阶段用户协助清单
4. **质量检查**: 每阶段必须通过验收
5. **持续优化**: 上线后进入增长优化阶段

---

**记住**: 出海网站成功需要系统性方法，每个阶段都至关重要，质量标准不可妥协！