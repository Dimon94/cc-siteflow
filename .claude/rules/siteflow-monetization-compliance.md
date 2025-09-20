# SiteFlow 变现合规要求规则

## Google Adsense合规要求

### 基础资格要求
1. **网站内容要求**
   - [ ] 原创内容比例 ≥95%
   - [ ] 页面内容有实际价值
   - [ ] 无版权侵权内容
   - [ ] 无误导性信息

2. **网站结构要求**
   - [ ] 清晰的导航结构
   - [ ] 用户友好的页面设计
   - [ ] 快速的页面加载速度
   - [ ] 移动端完全适配

3. **内容质量标准**
   - [ ] 每页最少300字有价值内容
   - [ ] 语法正确，无拼写错误
   - [ ] 逻辑清晰，结构完整
   - [ ] 定期内容更新

### 必需页面完整性
1. **法律政策页面**
   - [ ] Privacy Policy（隐私政策）
   - [ ] Terms of Service（服务条款）
   - [ ] Cookie Policy（Cookie政策）
   - [ ] Contact Us（联系我们）

2. **About页面要求**
   - [ ] 网站目的说明
   - [ ] 服务介绍
   - [ ] 联系信息
   - [ ] 免责声明

### Privacy Policy模板要素
```markdown
# Privacy Policy

## Information We Collect
- Usage data (how you use our website)
- Device information (browser type, IP address)
- Cookies and similar technologies

## How We Use Information
- To provide and improve our services
- To communicate with you
- To analyze website usage

## Third-Party Services
We use Google Analytics and Google AdSense, which may collect information...

## Your Rights
You have the right to:
- Access your personal information
- Request deletion of your data
- Opt-out of data collection

## Contact Us
Email: privacy@yourdomain.com
```

## 内容合规禁止项

### 严格禁止内容
1. **成人内容**
   - 色情或性暗示内容
   - 裸体图片或视频
   - 性服务推广

2. **暴力内容**
   - 暴力图片或视频
   - 威胁或恐吓内容
   - 仇恨言论

3. **非法活动**
   - 促进违法行为
   - 版权侵权内容
   - 欺诈或诈骗信息

4. **危险产品**
   - 武器销售
   - 毒品相关内容
   - 危险化学品

### 需要谨慎的内容
1. **医疗健康**
   - 避免医疗建议
   - 不推广未经证实的治疗
   - 添加适当免责声明

2. **金融服务**
   - 不提供投资建议
   - 避免金融产品推广
   - 风险提示必需

## 广告位置和用户体验

### 广告配置最佳实践
1. **广告密度限制**
   - 首屏广告不超过1个
   - 内容与广告比例 ≥60:40
   - 避免广告遮挡主要内容

2. **推荐广告位置**
   ```text
   页面顶部：728x90 横幅广告
   内容中部：336x280 矩形广告
   侧边栏：300x250 中等矩形
   页面底部：728x90 横幅广告
   ```

3. **移动端优化**
   - 使用响应式广告单元
   - 避免意外点击
   - 确保快速加载

### 用户体验平衡
1. **页面加载影响**
   - 广告不影响Core Web Vitals
   - 异步加载广告脚本
   - 预留广告位空间避免布局偏移

2. **用户交互友好**
   - 广告与功能按钮区分明显
   - 提供清晰的关闭按钮
   - 避免弹窗广告干扰

## ads.txt配置要求

### ads.txt文件配置
```bash
# ads.txt for yourdomain.com
google.com, pub-1234567890123456, DIRECT, f08c47fec0942fa0
```

### 配置位置
- 文件位置：网站根目录 `/ads.txt`
- 访问路径：`https://yourdomain.com/ads.txt`
- 内容格式：纯文本，每行一个记录

## 高CPC关键词策略

### 高价值领域识别
1. **商业服务类**
   - business phone numbers ($3-5 CPC)
   - virtual office services ($4-8 CPC)
   - company registration ($5-10 CPC)

2. **金融科技类**
   - payment processing ($8-15 CPC)
   - invoice generators ($3-6 CPC)
   - tax calculators ($5-12 CPC)

3. **法律服务类**
   - contract templates ($4-8 CPC)
   - legal document generators ($6-12 CPC)
   - compliance tools ($8-15 CPC)

### 内容扩展策略
1. **工具功能扩展**
   - 添加商业版本功能
   - 提供批量处理选项
   - 增加导出格式

2. **相关内容创建**
   - 行业应用案例
   - 最佳实践指南
   - 常见问题解答

## 合规监控和维护

### 定期检查清单
1. **月度检查**
   - [ ] 广告显示正常
   - [ ] 无政策违规警告
   - [ ] 收入数据分析
   - [ ] 用户体验评估

2. **季度审计**
   - [ ] 内容质量审查
   - [ ] 法律页面更新
   - [ ] 广告配置优化
   - [ ] 竞争对手分析

### 风险预警
1. **收入下降信号**
   - 单日收入下降>50%
   - 点击率异常变化
   - 广告展示量骤减

2. **政策风险信号**
   - Google警告邮件
   - 广告限制通知
   - 账户审核通知

## 收入优化策略

### A/B测试要素
1. **广告位置测试**
   - 不同位置效果对比
   - 广告尺寸优化
   - 颜色搭配测试

2. **内容优化测试**
   - 标题吸引力测试
   - 页面停留时间优化
   - 用户路径优化

### 数据监控指标
1. **关键指标**
   - RPM (每千次展示收入)
   - CTR (点击率)
   - CPC (每次点击成本)
   - Page views per session

2. **优化目标**
   - 月收入增长 >20%
   - 用户体验评分 >4.0
   - 页面加载速度 <3秒
   - 跳出率 <60%

## 国际化变现考虑

### 不同地区CPC差异
1. **高CPC地区**
   - 美国：$0.8-15.0
   - 加拿大：$0.6-12.0
   - 英国：$0.5-10.0
   - 澳大利亚：$0.4-8.0

2. **中等CPC地区**
   - 德国：$0.3-6.0
   - 法国：$0.3-5.0
   - 日本：$0.2-4.0

### 本地化策略
- 针对高CPC地区优化内容
- 使用当地相关的案例和数据
- 考虑时区和文化差异
- 本地化关键词研究

**核心原则：合规第一，收入第二，用户体验始终优先**
