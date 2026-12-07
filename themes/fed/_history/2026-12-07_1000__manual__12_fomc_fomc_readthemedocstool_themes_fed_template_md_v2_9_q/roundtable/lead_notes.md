## 第 1 轮 Lead 综合（soros）

{
  "action": "finalize",
  "questions": [],
  "confirmed_missing_indicators": [
    "us_pce_yoy",
    "us_core_pce_yoy",
    "us_ppi_yoy",
    "us_ppi_mom",
    "us_core_ppi_yoy",
    "us_ism_nonmanufacturing",
    "us_michigan_consumer_sentiment",
    "us_retail_sales_mom"
  ],
  "confirmed_event_mappings": [],
  "actions": [
    {
      "type": "monitoring",
      "priority": "P1",
      "summary": "监控2026-12-10美国11月核心CPI同比（预测2.9%，前值工具未返回）及后续PCE/通胀数据，对12月FOMC加息路径与SEP点阵图解读的影响",
      "target_flow": "macro_regime",
      "recurrence": "weekly",
      "confidence": 0.82
    },
    {
      "type": "follow_up",
      "priority": "P2",
      "summary": "验证2026-12-08/09 FOMC决议是否加息25bp（Polymarket加息25bp 96.5%）及SEP中值/措辞是否触发1月继续加息预期重定价",
      "target_flow": "macro_regime",
      "verification_date": "2026-12-10",
      "confidence": 0.78
    },
    {
      "type": "monitoring",
      "priority": "P2",
      "summary": "跟踪FOMC立场转边与治理风险：Warsh近30天转中性、Waller/Cook/Bowman/Jefferson转鹰；关注2026-12-13库克罢免相关听证会进展",
      "target_flow": "macro_regime",
      "recurrence": "weekly",
      "confidence": 0.7
    }
  ]
}

