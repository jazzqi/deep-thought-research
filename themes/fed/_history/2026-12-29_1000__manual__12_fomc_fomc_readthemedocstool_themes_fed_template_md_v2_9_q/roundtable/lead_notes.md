## 第 1 轮 Lead 综合（soros）

{
  "action": "finalize",
  "questions": [],
  "confirmed_missing_indicators": [
    "us_pce_yoy",
    "us_core_pce_yoy",
    "us_pce_mom",
    "us_core_pce_mom",
    "us_ppi_yoy",
    "us_core_ppi_yoy",
    "us_jolts_openings",
    "us_avg_hourly_earnings_yoy",
    "us_avg_hourly_earnings_mom",
    "us_retail_sales_mom",
    "us_ism_manufacturing_pmi",
    "us_ism_services_pmi",
    "us_michigan_consumer_sentiment",
    "us_michigan_1y_inflation_expectation",
    "us_initial_claims",
    "us_continuing_claims"
  ],
  "confirmed_event_mappings": [],
  "actions": [
    {
      "type": "monitoring",
      "priority": "P1",
      "summary": "监控2027-01-05/06/07发布的12月ISM、ADP与非农/失业率，验证“鹰派循环晚期”是否被就业走弱打破（触发1月加息概率从>90%回落）",
      "target_flow": "macro_regime",
      "recurrence": "weekly",
      "confidence": 0.68
    },
    {
      "type": "follow_up",
      "priority": "P1",
      "summary": "跟踪2027-01-26 FOMC前核心PCE/核心CPI与初请失业金：若核心PCE环比<=0.2%连续或失业率>=4.2%，检验市场82-92%加息25bp定价是否过度拥挤",
      "target_flow": "macro_regime",
      "verification_date": "2027-01-27",
      "confidence": 0.72
    },
    {
      "type": "alert",
      "priority": "P2",
      "summary": "若10Y突破5.20%或HY OAS快速扩张>50bp同时美元走强，视为财政供给+紧缩反身性负反馈触发信号，需下调风险资产风险预算",
      "target_flow": "risk_monitor",
      "confidence": 0.6
    }
  ]
}

