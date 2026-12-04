## 第 1 轮 Lead 综合（soros）

{
  "action": "finalize",
  "questions": [],
  "confirmed_missing_indicators": [
    "us_cpi_yoy",
    "us_cpi_mom",
    "us_core_cpi_yoy",
    "us_core_cpi_mom",
    "us_ppi_yoy",
    "us_ppi_mom",
    "us_core_ppi_yoy",
    "us_core_ppi_mom",
    "us_pce_yoy",
    "us_core_pce_yoy",
    "us_nonfarm_payrolls",
    "us_unemployment_rate",
    "us_avg_hourly_earnings_yoy",
    "us_avg_hourly_earnings_mom",
    "us_jolts_openings",
    "us_initial_jobless_claims",
    "us_continuing_claims",
    "us_retail_sales_mom",
    "us_ism_manufacturing_pmi",
    "us_ism_services_pmi",
    "us_michigan_consumer_sentiment",
    "us_michigan_inflation_expectations_1y",
    "us_michigan_inflation_expectations_5y",
    "us_2y_treasury_yield",
    "us_10y_treasury_yield",
    "us_dxy",
    "us_sofr"
  ],
  "confirmed_event_mappings": [],
  "actions": [
    {
      "type": "follow_up",
      "priority": "P1",
      "summary": "复核2026-12-09 FOMC决议、声明措辞、SEP点阵图与投票分歧，验证基准路径（加息25bp）是否兑现",
      "target_flow": "macro_regime",
      "confidence": 0.78,
      "verification_date": "2026-12-10"
    },
    {
      "type": "monitoring",
      "priority": "P1",
      "summary": "监控2026-12-10美国11月CPI（同比/核心同比）与后续PCE/非农，作为Fed反应函数与路径概率的触发/证伪信号",
      "recurrence": "weekly",
      "confidence": 0.75
    },
    {
      "type": "research",
      "priority": "P2",
      "summary": "补齐Fed独立性法律状态时间线（Cook相关听证/行政施压）及其对期限溢价与美元的二阶影响评估",
      "target_flow": "thesis_propose",
      "confidence": 0.65
    }
  ]
}

