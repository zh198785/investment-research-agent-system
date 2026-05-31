# 研究模板

## 投资问题模板

```yaml
question:
  id: ""
  created_at: ""
  topic: ""
  asset_or_industry: ""
  question: ""
  why_now: ""
  time_horizon: ""
  decision_needed_by: ""
```

## 信息卡片模板

```yaml
source_note:
  id: ""
  source_name: ""
  source_url: ""
  source_type: official | filing | exchange | media | research | social | other
  published_at: ""
  event_at: ""
  summary: ""
  key_claims: []
  verification_status: verified | partially_verified | unverified | contradicted
  investment_relevance: low | medium | high
  notes: ""
```

## 投资假设模板

```yaml
investment_hypothesis:
  id: ""
  asset: ""
  action_candidate: watch | paper_trade | manual_review | reject
  thesis: ""
  time_horizon: ""
  evidence_for: []
  evidence_against: []
  key_assumptions: []
  what_would_change_my_mind: []
  expected_scenarios:
    bull: ""
    base: ""
    bear: ""
  risk_controls:
    max_position_size: ""
    max_loss: ""
    stop_review_condition: ""
  confidence: low | medium | high
```

## 多智能体辩论模板

```yaml
agent_debate:
  hypothesis_id: ""
  bull_case:
    strongest_points: []
    weak_points: []
  bear_case:
    strongest_points: []
    weak_points: []
  risk_officer:
    key_risks: []
    max_loss_scenario: ""
    risk_decision: pass | revise | reject
  quant_researcher:
    testable_rules: []
    data_needed: []
    backtest_status: not_started | in_progress | passed | failed
  moderator_summary:
    conclusion: ignore | watch | research | paper_trade | manual_review | reject
    reason: ""
    next_actions: []
```

## 复盘模板

```yaml
postmortem:
  hypothesis_id: ""
  reviewed_at: ""
  outcome: win | loss | flat | still_open
  thesis_quality: good | mixed | poor
  process_quality: good | mixed | poor
  what_was_right: []
  what_was_wrong: []
  luck_vs_skill: ""
  rule_changes: []
```

