# SiteFlow 自动化质量关卡系统

## 质量关卡验证架构

### 验证函数库
每个阶段都有对应的自动化验证函数，主代理必须在阶段完成后执行：

```bash
#!/bin/bash
# SiteFlow质量验证脚本

# 阶段1: 关键词研究质量验证
validate_research_stage() {
  local site_id="$1"
  local project_dir=".claude/docs/siteflow/$site_id"
  local score=0
  local max_score=100
  local issues=()

  echo "🔍 执行阶段1质量验证..."

  # 检查必需文件存在 (20分)
  if [ -f "$project_dir/research/keyword-analysis-"*".md" ]; then
    score=$((score + 10))
  else
    issues+=("关键词分析文件缺失")
  fi

  if [ -f "$project_dir/research/competitor-analysis-"*".md" ]; then
    score=$((score + 10))
  else
    issues+=("竞品分析文件缺失")
  fi

  # 检查A级关键词数量 (30分)
  local a_keywords=$(grep -c "A级\|priority.*A" "$project_dir/research/"*"keyword-analysis"*".md" 2>/dev/null || echo 0)
  if [ "$a_keywords" -ge 5 ]; then
    score=$((score + 30))
  elif [ "$a_keywords" -ge 3 ]; then
    score=$((score + 20))
    issues+=("A级关键词数量不足($a_keywords < 5)")
  else
    issues+=("A级关键词严重不足($a_keywords < 3)")
  fi

  # 检查避坑验证 (25分)
  local pit_checks=("季节性检查" "直达答案检查" "视频墙检查" "品牌词检查")
  local passed_checks=0
  for check in "${pit_checks[@]}"; do
    if grep -q "$check.*通过\|$check.*✓" "$project_dir/research/"*".md" 2>/dev/null; then
      passed_checks=$((passed_checks + 1))
    fi
  done
  score=$((score + passed_checks * 6))  # 每项6.25分，约25分

  # 检查KDRoI数据完整性 (25分)
  if grep -q "KDRoI\|kdroi" "$project_dir/research/"*".md" 2>/dev/null; then
    local kdroi_lines=$(grep -c "KDRoI\|kdroi" "$project_dir/research/"*".md" 2>/dev/null || echo 0)
    if [ "$kdroi_lines" -ge 5 ]; then
      score=$((score + 25))
    else
      score=$((score + 15))
      issues+=("KDRoI数据不完整")
    fi
  else
    issues+=("缺少KDRoI计算数据")
  fi

  # 输出验证结果
  echo "📊 阶段1质量评分: $score/$max_score"

  if [ ${#issues[@]} -gt 0 ]; then
    echo "⚠️  发现问题:"
    printf '%s\n' "${issues[@]}"
  fi

  # 返回是否通过 (≥85分通过)
  [ "$score" -ge 85 ]
}

# 阶段4: 网站开发质量验证
validate_development_stage() {
  local site_id="$1"
  local project_dir=".claude/docs/siteflow/$site_id"
  local website_dir="$project_dir/website"  # 假设网站代码在这里
  local score=0
  local max_score=100
  local issues=()

  echo "🔍 执行阶段4质量验证..."

  # 检查基础文件结构 (20分)
  local required_files=("index.html" "style.css" "script.js")
  for file in "${required_files[@]}"; do
    if [ -f "$website_dir/$file" ]; then
      score=$((score + 7))  # 约20分
    else
      issues+=("缺少核心文件: $file")
    fi
  done

  # HTML语义化检查 (15分)
  if [ -f "$website_dir/index.html" ]; then
    # 检查基本SEO标签
    if grep -q "<title>" "$website_dir/index.html"; then
      score=$((score + 5))
    else
      issues+=("缺少title标签")
    fi

    if grep -q "<meta.*description" "$website_dir/index.html"; then
      score=$((score + 5))
    else
      issues+=("缺少meta description")
    fi

    if grep -q "<h1>" "$website_dir/index.html"; then
      score=$((score + 5))
    else
      issues+=("缺少H1标签")
    fi
  fi

  # 性能检查 (使用简化的文件大小检查) (25分)
  if [ -f "$website_dir/style.css" ]; then
    local css_size=$(stat -f%z "$website_dir/style.css" 2>/dev/null || echo 0)
    if [ "$css_size" -lt 50000 ]; then  # CSS < 50KB
      score=$((score + 10))
    else
      issues+=("CSS文件过大 (${css_size}B > 50KB)")
    fi
  fi

  if [ -f "$website_dir/script.js" ]; then
    local js_size=$(stat -f%z "$website_dir/script.js" 2>/dev/null || echo 0)
    if [ "$js_size" -lt 100000 ]; then  # JS < 100KB
      score=$((score + 10))
    else
      issues+=("JavaScript文件过大 (${js_size}B > 100KB)")
    fi
  fi

  # 响应式设计检查 (5分)
  if grep -q "viewport" "$website_dir/index.html" 2>/dev/null; then
    score=$((score + 5))
  else
    issues+=("缺少viewport meta标签")
  fi

  # 功能完整性检查 (20分)
  # 检查是否包含核心工具功能
  if grep -q "function\|const.*=\|var.*=" "$website_dir/script.js" 2>/dev/null; then
    score=$((score + 20))
  else
    issues+=("缺少核心JavaScript功能")
  fi

  # 代码质量检查 (15分)
  # 检查是否有基本的错误处理
  if grep -q "try\|catch\|error" "$website_dir/script.js" 2>/dev/null; then
    score=$((score + 8))
  else
    issues+=("缺少错误处理机制")
  fi

  # 检查是否有注释
  if grep -q "/\*\|//" "$website_dir/"*.{js,css,html} 2>/dev/null; then
    score=$((score + 7))
  else
    issues+=("代码缺少注释")
  fi

  echo "📊 阶段4质量评分: $score/$max_score"

  if [ ${#issues[@]} -gt 0 ]; then
    echo "⚠️  发现问题:"
    printf '%s\n' "${issues[@]}"
  fi

  [ "$score" -ge 85 ]
}

# 阶段5: SEO优化质量验证
validate_seo_stage() {
  local site_id="$1"
  local project_dir=".claude/docs/siteflow/$site_id"
  local website_dir="$project_dir/website"
  local score=0
  local max_score=100
  local issues=()

  echo "🔍 执行阶段5质量验证..."

  # 检查SEO审计报告 (20分)
  if [ -f "$project_dir/research/seo-audit-"*".md" ]; then
    score=$((score + 20))
  else
    issues+=("SEO审计报告缺失")
  fi

  # 检查基础SEO元素 (30分)
  if [ -f "$website_dir/index.html" ]; then
    # Title长度检查
    local title_length=$(grep -o "<title>.*</title>" "$website_dir/index.html" | sed 's/<[^>]*>//g' | wc -c)
    if [ "$title_length" -ge 30 ] && [ "$title_length" -le 60 ]; then
      score=$((score + 10))
    else
      issues+=("Title长度不合适 ($title_length 字符)")
    fi

    # Meta Description检查
    if grep -q "meta.*description.*content=.*[50-9]" "$website_dir/index.html"; then
      score=$((score + 10))
    else
      issues+=("Meta Description长度不合适")
    fi

    # H1-H6层次结构检查
    if grep -q "<h[1-6]>" "$website_dir/index.html"; then
      score=$((score + 10))
    else
      issues+=("缺少标题层次结构")
    fi
  fi

  # 结构化数据检查 (20分)
  if grep -q "application/ld+json\|schema.org" "$website_dir/index.html" 2>/dev/null; then
    score=$((score + 20))
  else
    issues+=("缺少结构化数据")
  fi

  # robots.txt和sitemap检查 (15分)
  if [ -f "$website_dir/robots.txt" ]; then
    score=$((score + 8))
  else
    issues+=("缺少robots.txt")
  fi

  if [ -f "$website_dir/sitemap.xml" ]; then
    score=$((score + 7))
  else
    issues+=("缺少sitemap.xml")
  fi

  # 图片alt属性检查 (15分)
  if [ -f "$website_dir/index.html" ]; then
    local img_count=$(grep -c "<img" "$website_dir/index.html" 2>/dev/null || echo 0)
    local alt_count=$(grep -c "alt=" "$website_dir/index.html" 2>/dev/null || echo 0)

    if [ "$img_count" -eq 0 ] || [ "$alt_count" -eq "$img_count" ]; then
      score=$((score + 15))
    else
      issues+=("图片alt属性不完整 ($alt_count/$img_count)")
    fi
  fi

  echo "📊 阶段5质量评分: $score/$max_score"

  if [ ${#issues[@]} -gt 0 ]; then
    echo "⚠️  发现问题:"
    printf '%s\n' "${issues[@]}"
  fi

  [ "$score" -ge 85 ]
}
```

### 质量评分系统

#### 评分标准
```yaml
质量等级:
  A级 (90-100分): 优秀，可直接进入下一阶段
  B级 (85-89分): 良好，minor问题修复后可继续
  C级 (70-84分): 合格，需要重要修复
  D级 (60-69分): 不合格，需要重做部分内容
  F级 (<60分): 失败，需要重新开始该阶段

权重分配:
  阶段1 (关键词研究):
    - 文件完整性: 20%
    - A级关键词: 30%
    - 避坑验证: 25%
    - 数据质量: 25%

  阶段4 (网站开发):
    - 文件结构: 20%
    - SEO基础: 15%
    - 性能优化: 25%
    - 功能完整: 20%
    - 代码质量: 20%

  阶段5 (SEO优化):
    - 审计报告: 20%
    - SEO元素: 30%
    - 结构化数据: 20%
    - 技术配置: 15%
    - 图片优化: 15%
```

### 失败处理和重试机制

```bash
# 质量关卡失败处理
handle_quality_failure() {
  local stage="$1"
  local score="$2"
  local site_id="$3"
  local issues=("${@:4}")

  echo "❌ 阶段 $stage 质量验证失败 (分数: $score)"

  if [ "$score" -ge 70 ]; then
    echo "🔧 执行自动修复..."
    auto_fix_issues "$stage" "$site_id" "${issues[@]}"

    # 重新验证
    echo "🔄 重新验证..."
    case "$stage" in
      "RESEARCH") validate_research_stage "$site_id" ;;
      "DEVELOPMENT") validate_development_stage "$site_id" ;;
      "SEO_OPTIMIZATION") validate_seo_stage "$site_id" ;;
    esac
  else
    echo "💀 质量严重不达标，需要重新执行该阶段"
    echo "📋 问题清单:"
    printf '%s\n' "${issues[@]}"

    # 标记阶段状态为失败
    mark_stage_failed "$stage" "$site_id" "${issues[@]}"
    return 1
  fi
}

# 自动修复功能
auto_fix_issues() {
  local stage="$1"
  local site_id="$2"
  local issues=("${@:3}")

  for issue in "${issues[@]}"; do
    case "$issue" in
      *"缺少title标签"*)
        echo "🔧 自动添加title标签..."
        # 实际修复逻辑
        ;;
      *"缺少meta description"*)
        echo "🔧 自动添加meta description..."
        # 实际修复逻辑
        ;;
      *"图片alt属性"*)
        echo "🔧 自动补充alt属性..."
        # 实际修复逻辑
        ;;
    esac
  done
}
```

### 持续监控和报告

```bash
# 生成质量报告
generate_quality_report() {
  local site_id="$1"
  local project_dir=".claude/docs/siteflow/$site_id"

  cat > "$project_dir/quality-report.md" << EOF
# 质量验证报告

## 项目概况
- 项目ID: $site_id
- 生成时间: $(date)
- 总体状态: $(get_overall_status "$site_id")

## 各阶段质量评分
$(get_stage_scores "$site_id")

## 待修复问题
$(get_pending_issues "$site_id")

## 建议优化项
$(get_optimization_suggestions "$site_id")
EOF
}
```

## 实施检查清单
- [ ] 每个阶段完成后必须执行对应的质量验证函数
- [ ] 质量分数低于85分不得进入下一阶段
- [ ] 自动修复机制优先处理常见问题
- [ ] 严重质量问题必须人工介入或重新执行
- [ ] 质量报告实时更新，记录所有验证历史