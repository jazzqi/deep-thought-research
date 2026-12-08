## 第 1 轮 Lead 综合（soros）

{
  "action": "finalize",
  "questions": [],
  "confirmed_missing_indicators": [],
  "confirmed_event_mappings": [],
  "actions": [
    {
      "type": "monitoring",
      "priority": "P1",
      "summary": "监控2026-12-10美国11月CPI/核心CPI（核心CPI同比预测2.9%，日历）及后续PCE发布，对12月FOMC加息后路径与SEP解读的影响",
      "target_flow": "macro_regime",
      "recurrence": "weekly",
      "confidence": 0.82
    },
    {
      "type": "follow_up",
      "priority": "P1",
      "summary": "验证2026-12-08/09 FOMC决议：是否+25bp至4.00–4.25%、SEP中值/分布与Warsh发布会措辞是否触发2027年1月再加息预期重定价",
      "target_flow": "macro_regime",
      "verification_date": "2026-12-10",
      "confidence": 0.8
    },
    {
      "type": "monitoring",
      "priority": "P2",
      "summary": "跟踪FOMC立场转边与治理风险：Warsh近30天鹰转中性、Waller/Cook/Bowman/Jefferson转鹰；关注2026-12-13库克罢免相关听证会进展（法律状态待确认）",
      "target_flow": "macro_regime",
      "recurrence": "weekly",
      "confidence": 0.7
    }
  ],
  "lead_override": {
    "confirmed": true,
    "reason": "增量补丁轮：现有index已含完整结构与核心判断；本轮已用query_fomc/query_fomc_members/query_fomc_market/query_calendar_events/query_raw_items核验政策基准、成员转边、市场定价与近14天事件。18237字为既有定版正文长度，非空稿；无阻断性信息缺口，分歧已记录，可定版。"
  }
}

