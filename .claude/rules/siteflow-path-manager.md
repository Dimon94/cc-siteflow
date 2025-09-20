# SiteFlow 路径管理器规则

## 统一路径管理机制

### 项目初始化函数
每次启动 `/siteflow-new` 时，主代理必须首先执行：

```bash
# 1. 解析输入参数
SITE_ID="$1"  # 如 SITE-001
KEYWORD="$2"  # 如 phone number generator
DATE=$(date +%Y%m%d)

# 2. 创建完整目录结构
mkdir -p ".claude/docs/siteflow/${SITE_ID}"/{research,requirements,development,monitoring,logs,tasks}

# 3. 验证目录创建成功
[ -d ".claude/docs/siteflow/${SITE_ID}" ] || exit 1
```

### 标准化路径模板
```yaml
路径变量:
  SITE_ID: 项目ID (格式: SITE-XXX)
  TARGET_KEYWORD: 目标关键词 (小写，空格转连字符)
  DATE: 执行日期 (格式: YYYYMMDD)
  DOMAIN: 域名 (仅在阶段6后可用)
  AGENT_NAME: 执行代理名称

路径模板:
  项目根目录: ".claude/docs/siteflow/{SITE_ID}/"
  项目状态: "{项目根目录}project-status.md"
  关键词分析: "{项目根目录}research/keyword-analysis-{TARGET_KEYWORD}-{DATE}.md"
  竞品分析: "{项目根目录}research/competitor-analysis-{TARGET_KEYWORD}-{DATE}.md"
  PRD文档: "{项目根目录}requirements/PRD.md"
  EPIC文档: "{项目根目录}requirements/EPIC.md"
  任务文档: "{项目根目录}tasks/TASK_{序号}.md"
  SEO审计: "{项目根目录}research/seo-audit-{DOMAIN}-{DATE}.md"
  变现分析: "{项目根目录}research/monetization-analysis-{DOMAIN}-{DATE}.md"
```

### 路径生成与验证机制
主代理在调用任何sub-agent前必须：

1. **预检查阶段**:
   ```bash
   # 验证项目目录存在
   PROJECT_DIR=".claude/docs/siteflow/${SITE_ID}"
   [ -d "$PROJECT_DIR" ] || {
     echo "项目目录不存在，正在创建..."
     mkdir -p "$PROJECT_DIR"/{research,requirements,development,monitoring,logs,tasks}
   }
   ```

2. **路径变量注入**:
   ```text
   调用sub-agent时，在prompt中明确指定：
   "请将分析报告保存到以下路径：
   .claude/docs/siteflow/SITE-001/research/keyword-analysis-phone-number-generator-20240920.md"
   ```

3. **后验证阶段**:
   ```bash
   # sub-agent执行后验证文件是否生成
   EXPECTED_FILE="path/to/expected/file.md"
   [ -f "$EXPECTED_FILE" ] || {
     echo "文档生成失败，重试..."
     # 重新调用sub-agent
   }
   ```

### 错误处理策略
```yaml
文件操作失败:
  - 权限错误: 检查目录权限，尝试用sudo创建
  - 空间不足: 检查磁盘空间，清理临时文件
  - 路径过长: 使用相对路径或缩短文件名

目录创建失败:
  - 逐级创建: 一级一级创建目录，定位具体失败点
  - 重试机制: 最多重试3次，间隔1秒
  - 备用路径: 如果标准路径失败，使用tmp目录

文档生成失败:
  - 格式验证: 检查生成的markdown语法
  - 内容验证: 确保包含必需的章节
  - 重新生成: 调整prompt重新调用代理
```

## 实施检查清单
- [ ] 每次 `/siteflow-new` 开始前创建完整目录结构
- [ ] 每次调用sub-agent前验证目标目录存在
- [ ] 每次sub-agent完成后验证文件已生成
- [ ] 发生错误时有明确的重试和恢复机制