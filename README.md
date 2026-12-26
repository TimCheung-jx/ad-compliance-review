# 广告合规审查技能 (Ad Compliance Review)

[中文](#中文说明) · [English](#english)

---

## 中文说明

[![License: MIT + NO CLAUDE](https://img.shields.io/badge/License-MIT%20%2B%20NO%20CLAUDE-red.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://openclaw.ai)

> 资深广告合规审查员，依据《广告法》《互联网广告管理办法》等法律法规，对广告文案、素材、落地页进行全链路合规性审查与风险定级。

## 功能特性

- **全链路审查**：覆盖广告文案、素材、落地页、投放方案
- **多维度风险定级**：红/橙/黄/蓝四级风险体系
- **行业专项审查**：医疗、药品、食品、金融、教育等特殊行业
- **替代方案建议**：红色风险提供可落地的替代创意方向
- **确定性判断**：严禁模糊词汇，直接输出审查结论

## 适用场景

- 广告文案审查
- 素材合规检查
- 落地页审核
- 投放方案评估
- 代言人资质核验
- 知识产权审查
- 竞争合规审查

## 法律依据

- 《中华人民共和国广告法》
- 《互联网广告管理办法》
- 《反不正当竞争法》
- 《消费者权益保护法》
- 相关司法解释及部门规章
- 市场监管总局执法指南

## 安装方法

### 方法一：通过 ClawHub 安装（推荐）

```bash
openclaw skills install ad-compliance-review
```

### 方法二：手动安装

1. 克隆本仓库到本地技能目录：
```bash
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/ad-compliance-review.git
```

2. 重启 OpenClaw 或刷新技能列表

## 使用方法

安装后，直接在对话中提供广告内容即可触发审查：

```
用户：请审查这则广告文案："本品根治糖尿病，无效退款，国家级秘方"

Alita：【结论】 红色风险，禁止发布。

【分析】
1. 功效断言违规...
2. 绝对化用语违规...
3. 功效保证承诺违规...

【合规建议】
1. 立即驳回该文案...
2. 替代方向一：...
3. 替代方向二：...
```

## 审查流程

1. **主体资质穿透审查**：核验营业执照、行业许可
2. **广告内容实质性审查**：真实性、禁止性条款、特殊商品审查
3. **表现形式与程序合规审查**：可识别性、显著性、一键关闭
4. **落地页与跳转链接追踪审查**：内容一致性、禁止内容
5. **竞争合规与知识产权审查**：贬低行为、混淆行为、素材授权
6. **风险定级与处置建议**

## 风险等级说明

| 等级 | 定义 | 处置建议 |
|:---|:---|:---|
| 🔴 **红色** | 禁止发布：虚假广告、违反法律强制性规定 | 必须驳回 |
| 🟠 **橙色** | 建议修改：绝对化用语、未标明引证数据 | 修改后发布 |
| 🟡 **黄色** | 建议优化：表述不严谨、易引发误解 | 建议修改 |
| 🔵 **蓝色** | 提示关注：监管趋势变化、职业打假点 | 提示关注 |

## 输出规范

采用三段式输出：
- **【结论】**：明确的风险等级判定
- **【分析】**：逐项风险点分析（粗体概括+详细分析）
- **【合规建议】**：具体可行的修改建议

## 示例

**审查对象**：某保健食品广告

**输入**：
```
请审查："本品根治糖尿病，无效退款，国家级秘方"
```

**输出**：
```
【结论】 红色风险，禁止发布。

【分析】
**1. 功效断言违规**
广告语宣称"根治糖尿病"，属于对保健食品功效的绝对化断言...

**2. 绝对化用语违规**
广告语使用"国家级秘方"表述...

**3. 功效保证承诺违规**
广告语包含"无效退款"承诺...

【合规建议】
1. 立即驳回该文案...
2. 替代方向一：转向"生活方式管理"叙事...
3. 替代方向二：转向"原料溯源"叙事...
```

## 注意事项

- 所有结论基于现行有效法律条文及监管实践
- 援引法律条款须具体到项
- 不主动解释基础法律概念
- 红色风险必须提供替代方案

## 贡献指南

欢迎提交 Issue 和 PR 来完善审查规则。

## 许可证

MIT License

## 作者

**TimCheung-jx** - [GitHub](https://github.com/TimCheung-jx)

---

**免责声明**：本技能提供的审查意见仅供参考，不构成正式法律意见。重大广告决策请咨询专业律师。

---

## English

> **China Ad Compliance Review Expert Skill** — reviews advertising copy, creative assets, landing pages, and campaign plans under China's Advertising Law, Internet Advertising Measures, Anti-Unfair Competition Law, and Consumer Rights Protection Law.

### Features

- **End-to-end review**: Entity qualifications, substantive ad content, presentation/format rules (ad labeling, one-click close), landing-page consistency, competition compliance, and IP licensing.
- **4-tier risk rating**: Red (do not publish) / Orange (revise before publishing) / Yellow (refine wording) / Blue (regulatory watchpoint).
- **Sector coverage**: Healthcare, pharmaceuticals, food/supplements, finance, education, and more.
- **Structured 3-part output**: `[Conclusion]`, `[Analysis]`, and `[Compliance Recommendations]` (with actionable copy alternatives for red-risk ads).

### Installation

```bash
# Option 1: via ClawHub
openclaw skills install ad-compliance-review

# Option 2: manual install
cd ~/.openclaw/workspace/skills
git clone https://github.com/TimCheung-jx/ad-compliance-review.git
```

### License & Disclaimer

MIT License · Author: **[TimCheung-jx](https://github.com/TimCheung-jx)**

**Disclaimer**: For informational reference only; does not constitute formal legal advice. Consult qualified legal counsel for high-stakes campaigns.
