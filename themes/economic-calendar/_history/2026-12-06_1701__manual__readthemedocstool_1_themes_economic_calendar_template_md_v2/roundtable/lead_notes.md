## 第 1 轮 Lead 综合（ackman）

{
  "action": "finalize",
  "questions": [],
  "confirmed_missing_indicators": [
    "us_10y_treasury_yield",
    "us_2y_treasury_yield",
    "dxy_usd_index",
    "brent_crude_spot",
    "gold_spot",
    "usdcnh",
    "us_core_cpi_yoy_monthly_fresh",
    "us_cpi_yoy_monthly_fresh",
    "us_unemployment_rate_monthly_fresh",
    "us_nfp_monthly_fresh",
    "us_retail_sales_mom_fresh",
    "cn_cpi_yoy_monthly_fresh",
    "cn_ppi_yoy_monthly_fresh",
    "cn_m2_yoy_monthly_fresh",
    "cn_pmi_manufacturing_official_fresh"
  ],
  "confirmed_event_mappings": [],
  "actions": [
    {
      "type": "monitoring",
      "priority": "P1",
      "summary": "跟踪 2026-12-08/09 FOMC（SEP）决议与点阵图：若2026/2027年末中位数上移或核心PCE预测再上修，触发久期/美元/成长股再定价",
      "target_flow": "macro_regime",
      "confidence": 0.78,
      "recurrence": "weekly"
    },
    {
      "type": "follow_up",
      "priority": "P1",
      "summary": "验证 2026-12-10 美国11月核心CPI同比（前值缺失/日历未回填，预测2.9%）：若≥3.1%确认通胀再加速，若≤2.7%支持加息尾声叙事",
      "target_flow": "macro_regime",
      "confidence": 0.7,
      "verification_date": "2026-12-10"
    },
    {
      "type": "monitoring",
      "priority": "P2",
      "summary": "监控中国11月CPI/PPI与社融/M2（12-09/10公布，日历缺共识）：PPI-CPI剪刀差是否继续扩大以判断输入性通胀vs内需通缩分化",
      "target_flow": "macro_regime",
      "confidence": 0.65,
      "recurrence": "monthly"
    }
  ]
}

