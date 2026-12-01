# 01｜精简报告 · C-BACKGROUND-GUARD-01（含审批恢复结论更正）

## 结论

**审批恢复：基线正常，不构成代码缺陷；上一轮判"缺陷"证据不足，予以更正。**
**后台干扰：确证存在通路，已最小门禁修复，候选 `c/background-guard-01 @ d87abd96`。**

## 一、零费复现（同一产品入口，0 真实请求）

在 `3ce33c84` 基线与新候选上分别用合成夹具跑：
`POST /api/ws/autonomy/tasks`（`executionMode:native`、`alwaysAsk:artifact_write`）→ 等 `waiting_approval` → `POST /api/ws/approvals/{id}`。

| 项 | 基线 `3ce33c84` | 门禁后 `d87abd96` |
| --- | --- | --- |
| 审批响应 | `task={id, resumed:true, error:''}` | 同左 |
| 任务结果 | `succeeded`，349ms | `succeeded`，348ms / 339ms |
| 显式 resume | 200，`resumed:true` | 未回退 |
| 账本请求 | 13 笔合成，无真实扣款 | 0 新增真实请求 |

**因此**：Z 原工单里「审批不恢复」是**漏读响应里的 `task.resumed/error`**，加上后台定时复盘请求混入试验账本造成的干扰；不是回调未装配、不是 runner 去重、也不是超时。Z 已确认回调装配与批准时未超时，与之吻合。

### 对上一轮候选的更正

上一轮 `c/c-approval-resume-01 @ 8bc9d36` 是在不完整证据下提交的，**不是本次阻断的必要修复**。其中：
- 「回调上移」「resumed 语义」「过期审批终态」三项属于稳健性增强，可留可不用；
- 「owner 判断去掉 `uid!=='owner'` 旁路」是独立安全加固，与本工单无关但方向正确。

请以本轮零费证据为准，不要因为那个候选而认为审批恢复曾有代码缺陷。

## 二、后台干扰根因与修复

`autonomy/index.js` 有两条无条件后台定时器：
1. 定时复盘（`runReview` → `learning.discoverOpportunities`）：启动 5 分钟首轮，默认每 6 小时，会新建 `kind=learning` 任务并走模型；
2. EvoCore 每 60 秒 `tick()`。

官方隔离试验档虽已关 `proactive`，但没关这两条——于是**非本次自然任务的定时复盘请求**混进同一付费试验账本，且可能与在途任务争用预算/槽位。

修复：官方隔离档配置显式 `backgroundGeneration:false`（含 `autonomy` 段），两条定时器都受该开关约束，关闭时写可见日志。**只关后台自动生成**；前台显式任务、网关、预算、审批门禁一律不动。

验证：后台门禁 3/3；零费审批复跑未回退；0 真实模型请求、0 费用。

## 三、给 Z 的可执行步骤

见 `02_交Z执行步骤.md`。核心：不要重置冻结池、不要开第三池绕过未知；先确认旧池封存无在途、后台开关生效，再用原授权剩余额度跑**一次**真实自然任务，并记录审批响应的 `task.resumed/error`。

## 四、坐标

- 后台门禁候选：`c/background-guard-01 @ d87abd9625a1fa2e5ea1ef3019ab5120b675a6b1` / Tree `75b4a1f2148e7aca2c237fcc3e14073047d029fa`
- 基线：`3ce33c8485b732e6181b07bd3b8717cad177649a`
- 生产 `release/z5.2.2 @ 4cec7a8e` 未动；两池原始数据、unknown 预留、冻结状态未触碰
