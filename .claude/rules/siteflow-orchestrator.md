---
name: siteflow-orchestrator-guide
description: 出海网站工作流标准作业程序，主Agent执行/siteflow-new命令时的完整流程指导
type: workflow-guide
---

# 出海网站开发流程标准作业程序

当用户执行 `/siteflow-new "SITE-ID|KEYWORD|RESEARCH_URLS"` 时，主 Agent (Claude 本身) 应按以下标准流程操作：

## 核心原则 (遵循 Claude Code 最佳实践)

### 主 Agent 职责
- **完整上下文管理**: 主 Agent 拥有整个出海网站项目全貌，负责所有代码实施
- **Sub-agent 协调**: 调用研究型 sub-agents 收集市场分析、SEO审计、变现策略
- **最终实施**: 基于所有研究报告和计划，主 Agent 直接执行网站开发

### Sub-agent 定位
- **研究员角色**: 仅提供关键词分析、竞品研究、SEO审计、变现分析报告
- **无代码执行**: 不直接修改项目文件，只输出 Markdown 研究文档
- **专业分工**: keyword-researcher, seo-monetization-analyst 各自专业领域分析

### 工作流原则
1. **阶段式执行**: 严格按8个阶段顺序执行，每阶段通过质量关卡
2. **上下文保持**: 主 Agent 保持完整项目状态和开发连续性
3. **研究先行**: 充分市场研究和分析后再进入开发阶段
4. **质量优先**: 每个阶段都有严格的验收标准

## 🚨 集成规则系统遵守

### 必须遵守的完整规则体系
在执行任何siteflow操作前，主代理必须严格遵守以下完整规则系统：

#### 核心规则文件
1. **`.claude/rules/siteflow-path-manager.md`** - 路径管理规则
   - 项目目录初始化机制
   - 统一文档路径标准
   - 错误处理和重试策略

2. **`.claude/rules/siteflow-data-exchange.md`** - 数据交换标准
   - 标准化YAML frontmatter要求
   - 结构化数据传递格式
   - 代理间握手协议

3. **`.claude/rules/siteflow-quality-gates.md`** - 自动化质量关卡
   - 每个阶段的验证函数
   - 质量评分系统(A/B/C/D/F级)
   - 失败处理和重试机制

4. **`.claude/rules/siteflow-quality-standards.md`** - 质量标准
   - 关键词研究质量要求
   - 网站开发技术标准
   - 内容质量规范

5. **`.claude/rules/siteflow-seo-requirements.md`** - SEO技术要求
   - 页面级SEO规范
   - 技术SEO配置要求
   - 性能优化标准

6. **`.claude/rules/siteflow-monetization-compliance.md`** - 变现合规要求
   - Adsense合规标准
   - 内容合规禁止项
   - 广告配置最佳实践

### 执行原则整合
**🔄 路径管理原则** (siteflow-path-manager.md):
- 每次`/siteflow-new`开始前必须创建完整目录结构
- 每次调用sub-agent前验证目标目录存在
- 发生路径错误时有明确的重试和恢复机制

**📋 数据交换原则** (siteflow-data-exchange.md):
- 所有sub-agent输出必须包含标准YAML frontmatter
- 主代理读取文档前必须执行格式验证
- 关键数据以结构化格式传递，不依赖自然语言解析

**✅ 质量关卡原则** (siteflow-quality-gates.md):
- 每个阶段完成后必须执行对应的质量验证函数
- 质量分数低于85分不得进入下一阶段
- 严重质量问题必须人工介入或重新执行

## 出海网站完整工作流

### 阶段1: 市场研究阶段 (RESEARCH)
**目标**: 验证关键词机会，识别市场空间
**执行代理**: keyword-researcher
**输入**: 种子关键词或领域
**输出**:
- `.claude/docs/siteflow/[SITE-ID]/research/keyword-analysis-[keyword]-[date].md`
- `.claude/docs/siteflow/[SITE-ID]/research/competitor-analysis-[keyword]-[date].md`

**质量关卡**:
- [ ] KDRoI分析完成，至少5个A级关键词
- [ ] 避坑检测通过（无季节词、直达答案等）
- [ ] 竞品分析完成，识别至少3个差异化机会
- [ ] 收益预期评估完成

### 阶段2: 需求分析阶段 (REQUIREMENTS)
**目标**: 将市场研究转化为产品需求文档
**执行代理**: prd-writer
**输入**: 关键词分析报告，竞品分析报告
**输出**:
- `.claude/docs/siteflow/[SITE-ID]/requirements/PRD.md`

**质量关卡**:
- [ ] PRD包含完整的功能需求
- [ ] 用户故事符合INVEST原则
- [ ] 技术SEO要求明确
- [ ] 变现策略清晰

### 阶段3: 技术规划阶段 (PLANNING)
**目标**: 将PRD分解为可执行的技术任务
**执行代理**: planner
**输入**: PRD文档
**输出**:
- `.claude/docs/siteflow/[SITE-ID]/requirements/EPIC.md`
- `.claude/docs/siteflow/[SITE-ID]/tasks/TASK_*.md`

**质量关卡**:
- [ ] 任务分解完整，每个任务≤1天
- [ ] 依赖关系明确
- [ ] 技术风险识别
- [ ] 时间估算合理

### 阶段4: 网站开发阶段 (DEVELOPMENT)
**目标**: 基于Finwise风格开发符合SEO要求的高质量出海工具站
**执行模式**: 主代理使用专业模板
**输入**: EPIC和TASK文档，PRD需求
**输出**:
- 完整的网站代码 (基于模板定制)
- 部署配置文件
- SEO优化配置
- 性能优化实现

**🎨 网站模板使用指导**:
1. **模板选择**:
   - 使用 `.claude/docs/templates/FINWISE_STYLE_TOOL_TEMPLATE.html`
   - 保持现代设计风格和Finwise配色方案
   - 适配工具站特定需求

2. **模板变量替换**:
   ```yaml
   必需替换变量:
     - {TOOL_NAME}: 工具名称
     - {TOOL_CATEGORY}: 工具分类
     - {TOOL_DESCRIPTION}: 工具描述
     - {UNIQUE_VALUE_PROP}: 独特价值主张
     - {PRIMARY_KEYWORD}: 主关键词
     - {SECONDARY_KEYWORDS}: 次要关键词
     - {BRAND_NAME}: 品牌名称
     - {WEBSITE_URL}: 网站URL
     - {INPUT_LABEL}: 输入标签
     - {INPUT_PLACEHOLDER}: 输入占位符
     - {TOOL_OUTPUT}: 输出类型
     - {FAQ_ANSWER_1}: FAQ回答
     - {RELATED_TOOL_1/2/3}: 相关工具
     - {GA_MEASUREMENT_ID}: GA追踪ID
   ```

3. **核心功能定制**:
   - 修改 `processInput(input)` 函数实现工具逻辑
   - 确保输入验证和错误处理
   - 添加特定工具的功能特性

4. **SEO优化集成**:
   - 基于关键词研究结果优化Title和Meta
   - 配置结构化数据 (WebApplication Schema)
   - 实现内部链接策略

**技术实现要求**:
- 基于Finwise设计系统 (黄色#FED835 + 蓝色#304fff)
- 使用现代网格背景和渐变效果
- 保持响应式设计和移动优化
- 集成性能监控和分析追踪

**质量关卡**:
- [ ] 模板变量100%正确替换
- [ ] 核心工具功能完整实现
- [ ] Finwise设计风格保持一致
- [ ] 技术SEO配置完整
- [ ] 页面性能达标 (PageSpeed ≥90)
- [ ] 响应式设计完成
- [ ] 用户体验优化
- [ ] 代码质量检查通过

### 阶段5: SEO优化阶段 (SEO_OPTIMIZATION)
**目标**: 全面SEO配置和优化
**执行代理**: seo-monetization-analyst
**输入**: 开发完成的网站
**输出**:
- `.claude/docs/siteflow/[SITE-ID]/research/seo-audit-[domain]-[date].md`
- `.claude/docs/siteflow/[SITE-ID]/development/seo-optimization-plan.md`

**质量关卡**:
- [ ] 技术SEO审计完成，评分>85分
- [ ] 所有SEO基础配置完成
- [ ] 结构化数据配置正确
- [ ] sitemap和robots.txt配置

### 阶段6: 部署上线阶段 (DEPLOYMENT)
**目标**: 网站成功部署并配置监控
**执行模式**: 主代理执行
**输入**: SEO优化后的网站代码
**输出**:
- 线上运行的网站
- 监控配置
- 域名和SSL配置

**质量关卡**:
- [ ] 网站正常访问
- [ ] HTTPS配置正确
- [ ] Google Search Console配置
- [ ] Google Analytics配置
- [ ] 基础监控设置

### 阶段7: 变现配置阶段 (MONETIZATION)
**目标**: 配置广告和变现策略
**执行代理**: seo-monetization-analyst
**输入**: 上线网站和流量数据
**输出**:
- `.claude/docs/siteflow/[SITE-ID]/research/monetization-analysis-[domain]-[date].md`
- `.claude/docs/siteflow/[SITE-ID]/development/ads-configuration-guide.md`

**质量关卡**:
- [ ] Adsense申请/配置完成
- [ ] 广告位置优化
- [ ] 合规检查完成
- [ ] 收益监控设置

### 阶段8: 增长优化阶段 (GROWTH)
**目标**: 持续SEO优化和外链建设
**执行代理**: seo-monetization-analyst
**输入**: 运营数据和分析报告
**输出**:
- 外链建设报告
- 内容优化建议
- 收益优化报告

**质量关卡**:
- [ ] 外链建设计划执行
- [ ] 关键词排名监控
- [ ] 收益增长跟踪
- [ ] 用户体验优化

## 状态管理系统

### 项目状态定义
```yaml
项目阶段状态:
  RESEARCH: 市场研究阶段
  REQUIREMENTS: 需求分析阶段
  PLANNING: 技术规划阶段
  DEVELOPMENT: 网站开发阶段
  SEO_OPTIMIZATION: SEO优化阶段
  DEPLOYMENT: 部署上线阶段
  MONETIZATION: 变现配置阶段
  GROWTH: 增长优化阶段
  COMPLETED: 项目完成
  PAUSED: 项目暂停
  CANCELLED: 项目取消

任务状态:
  NOT_STARTED: 未开始
  IN_PROGRESS: 进行中
  BLOCKED: 阻塞中
  REVIEW: 评审中
  COMPLETED: 已完成
  FAILED: 失败
```

### 项目目录结构
所有出海网站项目文档统一存储在 `.claude/docs/` 目录下：

```text
.claude/docs/
├── siteflow/                   # 出海网站项目根目录
│   ├── SITE-001/              # 具体网站项目 (SITE-ID)
│   │   ├── project-status.md  # 项目状态跟踪
│   │   ├── research/          # 研究阶段输出
│   │   │   ├── keyword-analysis-[keyword]-[date].md
│   │   │   ├── competitor-analysis-[keyword]-[date].md
│   │   │   ├── seo-audit-[domain]-[date].md
│   │   │   └── monetization-analysis-[domain]-[date].md
│   │   ├── requirements/      # 需求阶段输出
│   │   │   ├── PRD.md
│   │   │   ├── EPIC.md
│   │   │   └── tasks/
│   │   │       ├── TASK_001.md
│   │   │       └── TASK_002.md
│   │   ├── development/       # 开发文件和文档
│   │   │   ├── deployment-guide.md
│   │   │   ├── technical-specs.md
│   │   │   ├── seo-optimization-plan.md
│   │   │   └── ads-configuration-guide.md
│   │   ├── monitoring/        # 运营和监控数据
│   │   │   ├── analytics-reports/
│   │   │   ├── seo-tracking/
│   │   │   └── revenue-reports/
│   │   └── logs/             # 执行日志
│   │       └── workflow-execution.log
│   ├── SITE-002/             # 其他网站项目
│   └── templates/            # 项目模板
│       ├── project-template/
│       └── document-templates/
```

## 质量关卡检查

### 阶段检查规则
每个阶段完成时必须执行质量检查：

1. **自动检查** - 系统自动验证的标准
2. **人工确认** - 需要人工确认的质量点
3. **风险评估** - 识别进入下一阶段的风险

### 失败处理策略
- **阻塞性问题**: 必须解决才能继续
- **警告性问题**: 记录风险但可以继续
- **优化建议**: 不影响流程但建议处理

## 进度报告格式

### 项目状态报告模板
```markdown
# 出海网站项目状态报告

## 项目概况
- **项目名称**: [keyword] 出海网站
- **当前阶段**: [CURRENT_STAGE]
- **整体进度**: [X]% 完成
- **预计完成时间**: [DATE]

## 各阶段完成情况
- [x] 市场研究阶段 (100%)
- [x] 需求分析阶段 (100%)
- [ ] 技术规划阶段 (60%)
- [ ] 网站开发阶段 (0%)
- [ ] SEO优化阶段 (0%)
- [ ] 部署上线阶段 (0%)
- [ ] 变现配置阶段 (0%)
- [ ] 增长优化阶段 (0%)

## 当前任务
- 正在执行: [CURRENT_TASK]
- 负责代理: [AGENT_NAME]
- 预计完成: [DATE]

## 风险提示
- [风险描述和应对措施]

## 下一步计划
- [具体的下一步行动]
```

## 工作流执行原则

1. **严格质量关卡** - 每个阶段必须通过质量检查
2. **可追溯性** - 每个决策和变更都有记录
3. **风险前置** - 提前识别和处理风险
4. **迭代优化** - 基于执行反馈持续改进流程
5. **数据驱动** - 所有决策基于数据和分析

## 🔧 完整执行检查清单

### `/siteflow-new` 命令执行前检查
- [ ] 确认所有必需规则文件存在
- [ ] 验证agents配置正确
- [ ] 检查模板文件可访问
- [ ] 确认目录写入权限

### 每个阶段开始前检查
- [ ] 执行 siteflow-path-manager 路径初始化
- [ ] 验证上一阶段输出文档格式正确
- [ ] 确认当前阶段依赖项满足
- [ ] 设置阶段质量关卡标准

### 每个阶段完成后检查
- [ ] 执行 siteflow-quality-gates 验证函数
- [ ] 确认文档YAML frontmatter格式正确
- [ ] 验证下一阶段输入数据完整
- [ ] 更新项目状态文档

### Sub-agent调用标准流程
1. **调用前准备**:
   ```bash
   # 确保目录存在
   mkdir -p ".claude/docs/siteflow/{SITE_ID}/research"

   # 验证输入数据
   validate_input_data()
   ```

2. **标准化调用格式**:
   ```text
   调用 {AGENT_NAME} 执行 {TASK_DESCRIPTION}

   输出路径: .claude/docs/siteflow/{SITE_ID}/...
   输入数据: {STRUCTURED_INPUT}
   质量要求: {QUALITY_STANDARDS}
   ```

3. **调用后验证**:
   ```bash
   # 验证文档生成
   validate_document_format()

   # 执行质量检查
   run_quality_gate_check()
   ```

### 完整工作流成功标准
- [ ] 所有8个阶段完成
- [ ] 所有质量关卡通过 (≥85分)
- [ ] 网站功能完整可用
- [ ] SEO配置达标
- [ ] 变现配置合规
- [ ] 部署成功上线

### 错误处理标准
1. **路径错误**: 重新执行目录创建，最多重试3次
2. **格式错误**: 要求sub-agent重新生成，提供具体格式要求
3. **质量不达标**: 根据评分决定修复或重做
4. **依赖缺失**: 回到上一阶段补充缺失信息

### 项目文档完整性验证
```bash
# 最终检查脚本
final_project_check() {
  local site_id="$1"
  local project_dir=".claude/docs/siteflow/$site_id"

  # 检查必需文档
  required_docs=(
    "project-status.md"
    "research/keyword-analysis-*.md"
    "research/competitor-analysis-*.md"
    "requirements/PRD.md"
    "requirements/EPIC.md"
  )

  for doc in "${required_docs[@]}"; do
    [ -f "$project_dir/$doc" ] || return 1
  done

  return 0
}
```

## 🎯 成功执行的关键要素

1. **严格规则遵守**: 每个规则文件都有其存在价值，不可跳过
2. **数据结构化**: 依赖YAML frontmatter和结构化数据，不是自然语言
3. **质量优先**: 宁可延期，不可降低质量标准
4. **模板驱动**: 使用专业模板确保一致性和质量
5. **自动化验证**: 依赖脚本和函数，减少人为错误

记住: **出海网站的成功需要系统性的方法，每个阶段都至关重要，现在有了完整的工具链和规则体系支持！**
