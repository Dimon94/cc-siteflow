# 出海网站开发工作流 - SiteFlow

## 项目概述

这是一个专门用于出海网站开发的完整工作流体系，从关键词研究到网站盈利的端到端解决方案。

## 核心命令

### 主要工作流命令

#### `/siteflow-new "SITE-ID|KEYWORD|RESEARCH_URLS"`
启动新的出海网站完整工作流
- **格式**: SITE-ID必须为 SITE-XXX 格式
- **示例**: `/siteflow-new "SITE-001|phone number generator|https://semrush.com/data"`
- **执行**: 按8个阶段顺序执行完整流程

#### `/siteflow-status "SITE-ID"`
查看项目详细状态和进展
- **功能**: 显示各阶段完成情况、当前任务、风险提示
- **输出**: 项目状态总览、下一步建议、执行清单

## 完整工作流 (8个阶段)

### 阶段1: 市场研究 (RESEARCH)
- **目标**: 验证关键词机会，分析竞争格局
- **执行代理**: keyword-researcher
- **输出**: 关键词分析报告、竞品分析报告
- **质量关卡**: 至少5个A级关键词，避坑检测通过

### 阶段2: 需求分析 (REQUIREMENTS)
- **目标**: 将市场研究转化为产品需求文档
- **执行代理**: prd-writer
- **输出**: PRD文档
- **质量关卡**: 用户故事符合INVEST原则，技术要求明确

### 阶段3: 技术规划 (PLANNING)
- **目标**: 将PRD分解为可执行任务
- **执行代理**: planner
- **输出**: EPIC文档、TASK分解
- **质量关卡**: 任务≤1天，依赖关系清晰

### 阶段4: 网站开发 (DEVELOPMENT)
- **目标**: 开发高质量SEO友好网站
- **执行模式**: 主代理 + site-architect参考
- **输出**: 完整网站代码
- **质量关卡**: PageSpeed≥90分，SEO配置完整

### 阶段5: SEO优化 (SEO_OPTIMIZATION)
- **目标**: 全面SEO配置和优化
- **执行代理**: seo-monetization-analyst
- **输出**: SEO审计报告、优化方案
- **质量关卡**: SEO评分≥85分，技术配置完整

### 阶段6: 部署上线 (DEPLOYMENT)
- **目标**: 网站安全部署并配置监控
- **执行模式**: 主代理
- **输出**: 线上运行网站
- **质量关卡**: HTTPS正常，监控配置完成

### 阶段7: 变现配置 (MONETIZATION)
- **目标**: 配置Adsense和变现策略
- **执行代理**: seo-monetization-analyst
- **输出**: 变现分析报告、广告配置
- **质量关卡**: Adsense申请完成，合规检查通过

### 阶段8: 增长优化 (GROWTH)
- **目标**: 外链建设和持续优化
- **执行代理**: seo-monetization-analyst
- **输出**: 外链建设计划、增长报告
- **质量关卡**: 获得10个高质量外链，排名进入前50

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

### 避坑机制 (必须检查)
1. **季节词陷阱**: Google Trends检查，波动>70%需谨慎
2. **直达答案陷阱**: Google搜索有Featured Snippet直接回答的词
3. **视频墙陷阱**: SERP前5位被YouTube占据的词
4. **品牌词陷阱**: 包含特定品牌名的关键词
5. **极高KD陷阱**: KD>70的超高竞争词

### KDRoI计算公式
```
KDRoI = (Monthly Volume × CPC) ÷ KD
特殊处理: KD=0时使用KD=1避免除零错误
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

1. **启动项目**: `/siteflow-new "SITE-001|your-keyword"`
2. **跟踪进度**: `/siteflow-status "SITE-001"`
3. **按阶段执行**: 严格遵循8阶段流程
4. **质量检查**: 每阶段必须通过验收
5. **持续优化**: 上线后进入增长优化阶段

---

**记住**: 出海网站成功需要系统性方法，每个阶段都至关重要，质量标准不可妥协！