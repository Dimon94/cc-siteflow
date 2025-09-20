# SiteFlow 代理间数据交换标准

## 标准化文档格式

### YAML Frontmatter 数据结构
所有sub-agent生成的文档必须包含标准化的YAML frontmatter：

```yaml
---
# 元数据
siteflow_version: "1.0"
document_type: "keyword_analysis" | "competitor_analysis" | "seo_audit" | "monetization_analysis" | "prd" | "epic"
site_id: "SITE-001"
target_keyword: "phone number generator"
generated_by: "keyword-researcher"
generated_at: "2024-09-20T10:30:00Z"
stage: "RESEARCH" | "REQUIREMENTS" | "PLANNING" | "DEVELOPMENT" | "SEO_OPTIMIZATION" | "DEPLOYMENT" | "MONETIZATION" | "GROWTH"

# 状态信息
status: "completed" | "in_progress" | "failed"
quality_score: 85
validation_passed: true

# 结构化数据 (根据文档类型变化)
data:
  # 关键词分析专用
  keywords:
    - keyword: "phone number generator"
      volume: 12000
      kd: 25
      cpc: 2.5
      kdroi: 120
      priority: "A"
      risks: ["seasonal"]

  # 竞品分析专用
  competitors:
    - domain: "example.com"
      rank: 1
      da: 45
      traffic: 50000
      gaps: ["mobile optimization"]

  # SEO审计专用
  seo_metrics:
    pagespeed_score: 90
    mobile_friendly: true
    technical_issues: 3

  # 变现分析专用
  monetization:
    expected_revenue: 500
    high_cpc_keywords: ["business phone", "virtual number"]
    adsense_readiness: true

# 下一阶段输入
next_stage_inputs:
  primary_keywords: ["phone number generator", "random phone generator"]
  target_countries: ["US", "CA", "UK"]
  monetization_focus: "high_cpc_business_tools"
---
```

### 文档模板标准

#### 1. 关键词分析报告模板
```markdown
---
document_type: "keyword_analysis"
# [YAML frontmatter如上]
---

# 关键词分析报告

## 执行摘要
- **核心发现**: {核心发现不超过100字}
- **推荐行动**: {具体行动建议}
- **风险提示**: {主要风险点}

## A级关键词 (KDRoI > 100)
| 关键词 | 月搜索量 | KD | CPC | KDRoI | 风险 |
|--------|----------|----|----|-------|------|
| {keyword} | {volume} | {kd} | {cpc} | {kdroi} | {risks} |

## 避坑检测结果
- [x] 季节性检查: 通过
- [x] 直达答案检查: 通过
- [x] 视频墙检查: 通过
- [x] 品牌词检查: 通过

## 主代理执行指令
```yaml
# 主代理可直接解析的结构化指令
execute:
  - action: "create_prd"
    primary_keyword: "phone number generator"
    secondary_keywords: ["random phone", "fake phone number"]
    target_audience: "developers, testers"
  - action: "avoid_keywords"
    blacklist: ["seasonal_keyword_1", "brand_keyword_2"]
```
```

#### 2. PRD文档模板
```markdown
---
document_type: "prd"
# [YAML frontmatter]
---

# 产品需求文档 (PRD)

## 产品概述
{产品简介}

## 用户故事 (INVEST原则)
### 核心功能
- **作为** {用户角色}，**我想要** {功能需求}，**以便** {价值产出}

## 技术要求
### SEO要求
- Title格式: `{primary_keyword} - {function_description} | {brand}`
- Meta Description: {具体描述}
- H1结构: {标签层次}

## 主代理开发指令
```yaml
development_requirements:
  tech_stack: ["HTML5", "CSS3", "Vanilla JavaScript"]
  seo_requirements:
    title_template: "{primary_keyword} - Free Online Tool | {brand}"
    meta_description_template: "Generate {primary_keyword} for free. {value_proposition}. Try now!"
  performance_targets:
    pagespeed_score: 90
    lcp: 2.5
    fid: 100
    cls: 0.1
```
```

### 数据验证机制

#### 文档格式验证函数
主代理在读取sub-agent输出后必须执行验证：

```bash
# 验证YAML frontmatter
validate_document() {
  local file="$1"

  # 检查YAML frontmatter存在
  if ! head -20 "$file" | grep -q "^---$"; then
    echo "ERROR: 缺少YAML frontmatter"
    return 1
  fi

  # 检查必需字段
  local required_fields=("document_type" "site_id" "generated_by" "status")
  for field in "${required_fields[@]}"; do
    if ! grep -q "^${field}:" "$file"; then
      echo "ERROR: 缺少必需字段 $field"
      return 1
    fi
  done

  # 检查质量分数
  local quality_score=$(grep "quality_score:" "$file" | cut -d':' -f2 | tr -d ' ')
  if [ "$quality_score" -lt 70 ]; then
    echo "WARNING: 质量分数过低 ($quality_score < 70)"
  fi

  echo "SUCCESS: 文档格式验证通过"
  return 0
}
```

#### 结构化数据提取函数
```bash
# 提取关键词数据
extract_keywords() {
  local file="$1"

  # 使用yq或类似工具提取YAML数据
  yq '.data.keywords[]' "$file" > /tmp/keywords.json

  # 验证数据完整性
  jq -e '.keyword and .volume and .kd and .cpc and .kdroi' /tmp/keywords.json
}

# 提取开发指令
extract_development_instructions() {
  local file="$1"

  # 提取主代理执行指令
  yq '.next_stage_inputs' "$file" > /tmp/next_inputs.yaml

  echo "下一阶段输入已提取到 /tmp/next_inputs.yaml"
}
```

### 代理间握手协议

#### 阶段交接检查清单
每个阶段完成时，主代理必须验证：

```yaml
阶段1完成检查 (RESEARCH):
  输出文件:
    - keyword_analysis: 必需
    - competitor_analysis: 必需
  数据完整性:
    - A级关键词数量: >= 5
    - 避坑检测: 全部通过
    - 质量分数: >= 85
  下阶段输入:
    - primary_keywords: 已提取
    - target_audience: 已定义
    - monetization_keywords: 已识别

阶段2完成检查 (REQUIREMENTS):
  输出文件:
    - PRD.md: 必需
  数据完整性:
    - 用户故事: >= 3个，符合INVEST
    - 技术要求: SEO+性能要求完整
    - 开发指令: 结构化格式
  下阶段输入:
    - tech_stack: 已确定
    - feature_list: 已定义
    - seo_requirements: 已明确
```

## 实施检查清单
- [ ] 所有sub-agent必须使用标准YAML frontmatter格式
- [ ] 主代理读取文档前必须执行格式验证
- [ ] 每个阶段完成后执行数据完整性检查
- [ ] 关键数据以结构化格式传递，不依赖自然语言解析
- [ ] 建立错误重试机制，格式不符时要求sub-agent重新生成