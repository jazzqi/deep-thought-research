## 第 1 轮 Lead 综合（soros）

{
  "action": "finalize",
  "questions": [],
  "confirmed_missing_indicators": [
    "us_core_pce_yoy",
    "us_pce_yoy",
    "us_cpi_yoy_latest_release",
    "us_cpi_mom_latest_release",
    "us_core_cpi_mom_latest_release",
    "us_ppi_yoy_latest_release",
    "us_ppi_mom_latest_release",
    "us_retail_sales_mom",
    "us_jolts_openings",
    "us_ism_manufacturing_pmi",
    "us_ism_services_pmi",
    "us_michigan_consumer_sentiment",
    "us_avg_hourly_earnings_yoy",
    "us_nonfarm_payrolls_change",
    "fed_funds_target_upper"
  ],
  "confirmed_event_mappings": [],
  "actions": [
    {
      "type": "follow_up",
      "priority": "P1",
      "summary": "核验2026-12-10美国11月CPI完整发布（总体/核心同比与环比、服务分项）及市场反应，判断是否推翻“1月暂停/评估”基线",
      "target_flow": "macro_regime",
      "verification_date": "2026-12-11",
      "confidence": 0.78
    },
    {
      "type": "monitoring",
      "priority": "P2",
      "summary": "每周跟踪初请/续请失业金、非农修正与核心PCE环比，评估就业降温是否触发Fed反应函数从抗通胀转向平衡",
      "target_flow": "macro_regime",
      "recurrence": "weekly",
      "confidence": 0.72
    },
    {
      "type": "alert",
      "priority": "P2",
      "summary": "若Polymarket 1月加息概率维持>60%但CPI/PCE未再超预期，提示前端利率与美元的拥挤再定价风险",
      "target_flow": "macro_regime",
      "confidence": 0.64
    }
  ]
}

