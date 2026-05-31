# 风控与合规

## 基本态度

这个项目只能作为投资研究与决策辅助工具，不能承诺收益，也不能替代持牌投资顾问。真实资金决策必须由人最终确认。

参考约束：

- SEC 对自动化投资建议和 robo-adviser 的资料强调，自动化工具也需要关注适当性、披露、监督和投资者理解。
- FINRA 关于 AI 在证券行业中的资料强调，使用 AI 不会免除既有的监督、记录、沟通和公平交易义务。
- 投资者教育资料通常强调资产配置、分散化、投资期限和风险承受能力的重要性。

官方参考：

- SEC Automated Investment Advice: https://www.sec.gov/about/divisions-offices/office-strategic-hub-innovation-financial-technology-finhub/automated-investment-advice
- FINRA AI Regulatory Notice 24-09: https://www.finra.org/rules-guidance/notices/24-09
- SEC Asset Allocation, Diversification, and Rebalancing: https://www.sec.gov/about/reports-publications/investorpubsassetallocationhtm
- FINRA Automated Investment Tools: https://www.finra.org/investors/alerts/automated-investment-tools

## 红线

系统不得：

- 保证收益或暗示稳赚。
- 鼓励使用借贷、杠杆或高风险衍生品来追求短期暴利。
- 在未验证身份、权限、账户和风险参数前执行交易。
- 只展示支持买入的证据。
- 删除失败案例或修改历史决策记录。
- 诱导用户忽略自身现金流、债务、家庭责任和投资期限。

## 风险预算

建议从组合级风控开始定义，而不是从单个机会开始：

```yaml
portfolio_risk_policy:
  max_single_position_loss: "0.5%-1.0% of portfolio"
  max_single_asset_weight: "5%-15%, depends on asset type"
  max_single_industry_weight: "20%-30%"
  max_total_drawdown_alert: "5%"
  max_total_drawdown_stop_review: "10%"
  min_cash_buffer_months: 6
  leverage_allowed: false
  derivatives_allowed: false
```

以上数值是初始占位，需要根据个人资产、收入稳定性、投资经验和风险承受能力重新设定。

## 决策门禁

任何方案从研究到真实执行，必须经过以下门禁：

1. 信息可信度通过。
2. 投资假设完整。
3. 反方证据完整。
4. 回测或历史类比完成。
5. 压力测试完成。
6. 组合风险通过。
7. 人工确认。
8. 执行后自动进入复盘队列。

## 输出模板

```yaml
decision_package:
  decision: ignore | watch | research | paper_trade | manual_review | reject
  asset: ""
  thesis: ""
  evidence_for: []
  evidence_against: []
  expected_return_scenarios:
    base: ""
    bull: ""
    bear: ""
  max_loss_assumption: ""
  position_size: ""
  invalidation_rules: []
  review_date: ""
  human_approval_required: true
```

## 复盘机制

每个投资假设都必须在事后被复盘：

- 结论对了吗？
- 如果对，是因为逻辑正确还是运气？
- 如果错，是信息错、推理错、估值错、仓位错，还是纪律错？
- 哪个智能体的判断最有价值？
- 哪个智能体产生了误导？
- 下一次要修改哪些规则？

