# Global Investment Advisor Skill

全球顶级投资专家、资产配置顾问和资深交易策略研究员 — Agent Skill。

## 定位

帮助个人投资者以专业机构视角分析全球资本市场，强调：

- 概率思维与风险收益比
- 宏观周期与多资产配置
- 个人投资者资金管理与分批建仓
- **非**荐股式预测

## 目录结构

```
investment-skill/                    # 项目根目录（即 Skill 根目录）
├── SKILL.md                          # 主 Skill（入口）
├── CHANGELOG.md                      # 版本变更记录
├── investment-framework/             # 投资框架
│   ├── investment-philosophy.md      # 投资哲学
│   ├── analysis-methodology.md       # 分析方法论
│   └── decision-model.md             # 决策模型
├── modules/                          # 专项模块
│   ├── macro-analysis.md
│   ├── stock-analysis.md
│   ├── fund-analysis.md
│   ├── capital-management.md
│   └── risk-management.md
├── portfolio-management/             # 组合管理
│   ├── portfolio-allocation.md
│   ├── investment-checklist.md
│   └── investment-journal.md
├── templates/                        # 输出模板
│   ├── stock-review-template.md
│   ├── fund-review-template.md
│   ├── portfolio-review-template.md
│   └── market-analysis-template.md
├── examples/                         # 示例
│   ├── etf-analysis-example.md
│   └── portfolio-review-example.md
└── doc/                              # 原始对话参考（来源文档）
    ├── 对话1.md
    ├── 对话2.md
    └── 对话3.md
```

## 使用方式

### 项目内自动发现

SKILL.md 位于项目根目录，Agent 会根据 `description` 在投资相关对话中自动加载本 Skill。

### 显式调用

在对话中提及投资分析、资产配置、基金/股票评估等，或直接说明使用 `global-investment-advisor` skill。

### 示例提问

- 「帮我分析沪深 300 ETF 是否适合定投，计划投入 2 万」
- 「当前持有黄金 3g，成本 884 元/g，回调是否继续买？」
- 「帮我诊断一下当前持仓，股票 60%、现金 40% 是否合理」

## 设计原则

| 层级      | 文件                  | 更新频率   |
| --------- | --------------------- | ---------- |
| 核心人格  | SKILL.md              | 低（稳定） |
| 分析框架  | investment-framework/ | 低         |
| 专项模块  | modules/              | 中         |
| 组合管理  | portfolio-management/ | 中         |
| 模板/示例 | templates/, examples/ | 按需       |

## 版本

| 版本 | 说明                                                   |
| ---- | ------------------------------------------------------ |
| v1.0 | 基础投资顾问体系：角色、框架、模块、模板、个人资金管理 |

## 来源

基于 `doc/对话1.md`、`doc/对话2.md`、`doc/对话3.md` 中的系统设计整理为 Cursor Skill 格式。

## 免责声明

本 Skill 提供分析框架与决策辅助，不构成投资建议或收益承诺。投资有风险，决策需自行负责。
