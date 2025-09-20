---
name: siteflow-new
description: 启动新的出海网站完整工作流。格式：/siteflow-new "SITE-123|phone number generator|https://semrush.com/keyword-data"
---

# SiteFlow-New - 出海网站完整工作流

## 命令格式
```text
/siteflow-new "SITE_ID|KEYWORD|RESEARCH_URLS"
```

### 参数说明
- **SITE_ID**: 网站项目编号 (格式: SITE-XXX)
- **KEYWORD**: 目标关键词 (例如: phone number generator)
- **RESEARCH_URLS**: 初始研究资料URL，多个用逗号分隔 (可选)

### 示例
```text
/siteflow-new "SITE-001|phone number generator|https://semrush.com/keyword-data"
/siteflow-new "SITE-002|QR code generator|https://ahrefs.com/keywords,https://trends.google.com"
/siteflow-new "SITE-003|invoice generator"
```

## 完整工作流执行

遵循 `.claude/rules/siteflow-orchestrator.md` 规则编排执行以下完整流程：

### 🔍 阶段1: 市场研究 (RESEARCH)
**目标**: 验证关键词机会，分析竞争格局
**执行时间**: 2-3小时

**任务序列**:
1. **关键词深度分析**
   - 调用 keyword-researcher 代理
   - 执行KDRoI计算和避坑检测
   - 输出: `.claude/docs/siteflow/[SITE-ID]/research/keyword-analysis-[keyword]-[date].md`

2. **竞品SERP分析**
   - 分析前10位竞争对手
   - 识别差异化机会点
   - 输出: `.claude/docs/siteflow/[SITE-ID]/research/competitor-analysis-[keyword]-[date].md`

**质量关卡检查**:
- [ ] 至少发现5个A级优先关键词 (KDRoI > 100)
- [ ] 无陷阱词汇 (季节词、直达答案、视频墙)
- [ ] 竞品差异化机会明确
- [ ] 收益预期评估 > $500/月

### 📋 阶段2: 需求分析 (REQUIREMENTS)
**目标**: 将市场研究转化为产品需求文档
**执行时间**: 1-2小时

**任务序列**:
1. **PRD文档生成**
   - 调用 prd-writer 代理
   - 基于关键词分析生成PRD
   - 输出: `.claude/docs/siteflow/[SITE-ID]/requirements/PRD.md`

**质量关卡检查**:
- [ ] 用户故事完整且符合INVEST原则
- [ ] 技术SEO要求明确
- [ ] 变现策略清晰
- [ ] 功能范围适度 (MVP + 增强功能)

### 📊 阶段3: 技术规划 (PLANNING)
**目标**: 将PRD分解为可执行的开发任务
**执行时间**: 1小时

**任务序列**:
1. **任务分解规划**
   - 调用 planner 代理
   - 分解为原子任务 (≤1天)
   - 输出: `EPIC.md` 和 `tasks/TASK_*.md`

**质量关卡检查**:
- [ ] 所有任务≤1天工作量
- [ ] 任务依赖关系清晰
- [ ] 技术风险识别完整
- [ ] 开发时间预估≤5天

### 💻 阶段4: 网站开发 (DEVELOPMENT)
**目标**: 开发高质量的SEO友好网站
**执行时间**: 3-5天

**任务序列**:
1. **核心功能开发**
   - 参考 site-architect 模板
   - 实现工具核心功能
   - 配置基础SEO要素

2. **页面完善**
   - 国家/地区页面生成
   - FAQ和相关内容页面
   - 法律合规页面

3. **性能优化**
   - 图片压缩和CDN配置
   - 代码压缩和优化
   - Core Web Vitals优化

**质量关卡检查**:
- [ ] PageSpeed Insights ≥90分
- [ ] 响应式设计完整
- [ ] 基础SEO配置完成
- [ ] 核心功能测试通过

### 🎯 阶段5: SEO优化 (SEO_OPTIMIZATION)
**目标**: 全面SEO配置和技术优化
**执行时间**: 1-2天

**任务序列**:
1. **技术SEO审计**
   - 调用 seo-monetization-analyst 代理
   - 全面SEO技术检查
   - 输出: `research/seo-audit-[domain]-[date].md`

2. **优化实施**
   - 根据审计报告修复问题
   - 结构化数据配置
   - sitemap和robots.txt优化

**质量关卡检查**:
- [ ] SEO审计评分≥85分
- [ ] 结构化数据验证通过
- [ ] 移动友好性100%
- [ ] 所有SEO基础要素完整

### 🚀 阶段6: 部署上线 (DEPLOYMENT)
**目标**: 网站安全部署并配置监控
**执行时间**: 半天

**任务序列**:
1. **域名和托管配置**
   - 域名注册 (优先.com)
   - Vercel + Cloudflare部署
   - SSL证书配置

2. **监控配置**
   - Google Search Console验证
   - Google Analytics配置
   - 基础性能监控

**质量关卡检查**:
- [ ] 网站正常访问 (HTTPS)
- [ ] GSC和GA配置完成
- [ ] DNS解析正确
- [ ] 监控告警设置

### 💰 阶段7: 变现配置 (MONETIZATION)
**目标**: 配置Adsense和优化变现策略
**执行时间**: 1-2天

**任务序列**:
1. **变现策略分析**
   - 调用 seo-monetization-analyst 代理
   - 高CPC词汇挖掘
   - 输出: `research/monetization-analysis-[domain]-[date].md`

2. **Adsense配置**
   - 广告位置优化
   - 合规检查完成
   - ads.txt配置

**质量关卡检查**:
- [ ] Adsense申请提交
- [ ] 广告配置符合最佳实践
- [ ] 合规页面完整
- [ ] 用户体验影响≤10%

### 📈 阶段8: 增长优化 (GROWTH)
**目标**: 外链建设和持续优化
**执行时间**: 持续进行

**任务序列**:
1. **外链建设**
   - AI导航站提交
   - 资源页面外联
   - 社区推广

2. **内容扩展**
   - 基于高CPC词汇创建内容
   - FAQ和用户指南完善
   - 博客内容创建

**质量关卡检查**:
- [ ] 至少获得10个高质量外链
- [ ] 关键词排名进入前50
- [ ] 月自然流量>1000
- [ ] 月收入>$100

## 项目状态管理

### 自动创建项目结构
```text
.claude/docs/siteflow/[SITE-ID]/
├── project-status.md          # 项目进度跟踪
├── research/                  # 所有研究报告
│   ├── keyword-analysis-[keyword]-[date].md
│   ├── competitor-analysis-[keyword]-[date].md
│   ├── seo-audit-[domain]-[date].md
│   └── monetization-analysis-[domain]-[date].md
├── requirements/              # PRD和任务分解
│   ├── PRD.md
│   ├── EPIC.md
│   └── tasks/
├── development/               # 开发文件和文档
├── monitoring/                # 运营数据
└── logs/                     # 执行日志
```

### 状态跟踪和报告
- 实时进度更新
- 质量关卡检查记录
- 风险识别和应对
- 阶段性里程碑报告

## 执行原则
1. **严格按阶段执行** - 不可跳过质量关卡
2. **数据驱动决策** - 每个决策基于分析结果
3. **快速迭代** - 30天内完成MVP上线
4. **质量优先** - 宁可延期也不降低标准

## 风险管理
- **关键词风险**: 实时监控竞争度变化
- **技术风险**: 提前识别开发难点
- **合规风险**: 严格遵循Adsense政策
- **时间风险**: 合理设置缓冲时间

执行命令后，将启动完整的8阶段出海网站工作流，确保从关键词研究到收益产生的全流程系统化执行。
