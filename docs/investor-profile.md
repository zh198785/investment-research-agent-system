# 投资者画像

系统的第一份输入不是市场观点，而是人的约束。没有个人画像，任何“投资建议”都可能是错配的。

## 画像模板

```yaml
investor_profile:
  base_currency: CNY
  investable_assets: ""
  monthly_income_stability: low | medium | high
  emergency_fund_months: ""
  debt_pressure: low | medium | high
  investment_experience: beginner | intermediate | advanced
  time_horizon:
    short_term_needs: ""
    medium_term_goals: ""
    long_term_goals: ""
  risk_tolerance:
    max_acceptable_drawdown: ""
    max_single_position_loss: ""
    reaction_to_10_percent_loss: ""
  liquidity_needs:
    required_cash_buffer: ""
    upcoming_large_expenses: []
  constraints:
    leverage_allowed: false
    derivatives_allowed: false
    single_stock_allowed: ""
    crypto_allowed: ""
    overseas_assets_allowed: ""
  preferences:
    preferred_assets: []
    excluded_assets: []
    tax_considerations: ""
```

## 使用方式

- 每个投资假设都要检查是否匹配投资者画像。
- 画像没有填完整时，只允许输出 `watch` 或 `research`，不允许进入 `manual_review`。
- 发生收入、债务、家庭开支、投资期限变化时，需要重新生成风险预算。

