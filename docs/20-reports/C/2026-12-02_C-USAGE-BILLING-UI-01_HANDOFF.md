# 03｜交 Z 独立验证：用量计费 UI

**唯一坐标**：`c/usage-billing-ui-01 @ de0b7a5` / Tree `bd48c048`（基线 `3ce33c84`）

独立候选，不包含审批恢复修复（那一项已单独交你，避免 UI 改动挡住主线）。G 裁决后可合并。

## 接口

`GET /api/ws/billing/usage?range=today|month|all`，主人专属。响应分四块：`sources`（数据来源与行数）、`production`（本实例 usage.jsonl）、`trial`（本进程账本）、`balance`（官方余额快照 + WorkBuddy 积分）。

## 请重点核对

1. **数据来源对照**：把 `sources.production.rowsRead` 与 `data/usage.jsonl` 行数、`trial.totals` 与实际 SQLite 对一下；未启用试验账本时应明确 `ledger_not_enabled` 且不读别的目录。
2. **口径不混算**：官方余额、估算区间、账本占用、在途预留、未知费用、实际扣款、积分是七种东西。截图里的数值是**合成数据**（页面与接口都标了），不要当真实扣款。
3. **价表过期**：若 `tariff.valid=false`，估算必须显示未知；请确认这符合你们的账务口径。
4. **手机界面**：390px 下卡片单列、表格横滑；1280px 下两列。截图见 `evidence/billing-mobile.png`、`billing-desktop.png`。
5. **不回显敏感信息**：账号标签、密钥、请求内容、完整 taskId 都不应出现在响应或页面里。

## 未做

不探活、不轮询、不做付费请求、不把 token 换算积分、不把隔离实验 5 元当生产限额。Z 的真实环境验证请在既有授权预算内、不新增调用的前提下进行。
