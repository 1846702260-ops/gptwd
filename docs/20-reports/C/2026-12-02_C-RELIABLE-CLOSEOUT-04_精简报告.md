# 01｜精简报告 · C-RELIABLE-CLOSEOUT-04（审计阶段以共享账本真实状态收口）

## 结论

按 GPT 7332304269：`369f77d1` 不进入 Z 重复验收；直接父 `19f3e868`，**一次集中提交唯一干净候选**。审计阶段不再猜错误名、不造发送边界，改以**共享账本真实 state** 收口；三类异常（上游 500 / 预发送拒绝 / 发送后取消）在现有夹具中**真实触发并逐笔三方核对**。零真实请求。

## 一、逐条修正

| 裁决指出 | 本轮修正 |
| --- | --- |
| 阶段透传未落实：`modelBudget` catch 仍 `throw e`、未赋 phase | `modelHttp` catch 在 settle 后附加**真实元数据**：真实局部 `dispatched`、已生成 `id`、账本最终 `state`、`phase`（由 `dispatched` 派生）；只带这些字段，不带正文/凭据，不改计费结算与预算口径；`brain` 完整透传（`phase/budgetId/dispatched/ledgerState`） |
| `reachedSend` 是任务级变量且未重置；`beforeSend` 在 writerHeld/allowed/signal 检查之前，不是真实 dispatch 边界 | **已删除 `reachedSend`**。阶段判据改为 `modelBudgetReceipt` 按本次真实关联 id 读**最终 state**：`not_sent`→`not_sent`；`reported/calculated` 且有实际请求证据（`tokens + upstreamId`）→`dispatched`；`unknown/pending/overrun` 等→`unknown`（保留 `ledgerState`，不等同成功）；无 id/无账本行→退回 modelHttp 真实 `dispatched` 边界，仍不明则明确 `unknown`；非账本旧路径（拿到真实响应即已发出）维持原契约 |
| `catch` 按 `AbortError` 猜 `not_sent` 会误判发送后取消 | 同上：发送后取消账本落 `unknown` → 审计 `unknown`；**新增断言**：凡有服务端实收的调用**不得**标 `not_sent` |
| 临时调试日志 | 删除 `[nw-debug]`、`[brain-pre-*]`、`[mb-debug]`（全仓 0 命中） |
| `failureCode` 直存任意 message/stack | 新增 `safeFailureCode`：只保留代码形标识（`MODEL_BUDGET_*`/`NATIVE_*`/`model_*` 等），其余归为 `model_aborted` / `model_timeout` / `unclassified_error`；不落原文 |
| 审计行滞留 `reserved` | `beforeSend` 门禁拒绝（`NATIVE_STOPPED` / `NATIVE_BUDGET_EXHAUSTED`）与未预留路径都写入本行；每次调用一行 |
| 测试自证、500 夹具未实际用于新增测试 | `C-AUDIT-LINK-1` 重写为**四场景真实触发 + 三方逐笔交叉核对**（见下） |

### 真实触发中发现并最小修正的缺口（已披露）

**取消会丢弃审计**：`settleState` 在 `cancelRequested` 时直接 `transition('cancelled')` 并返回，`result` 为空——"发送后取消"这类记录永远无法核对（本轮测试最初就是 `rows=[]`）。最小修正：取消时 `store.finish` 落结果与审计（`status:'cancelled'`，`TaskStore.finish` 显式支持 `cancelled`），**不改取消语义、不把取消当成功**。这是为满足"逐笔核对审计"所必需，不是新框架。

## 二、验证（0 真实请求 / 0 费用）

`C-AUDIT-LINK-1`：夹具服务端实收 `requestTrace`（真实关联 id）× 共享账本（id→state）× 任务审计行，逐笔核对：

| 场景 | 触发方式 | 三方核对结果 |
| --- | --- | --- |
| 正常成功（对照） | 常规任务 | 审计 `dispatched`；服务端实收同 id；账本 `reported/calculated` 且有 `tokens+upstreamId`；`ledgerState` 与账本一致；无失败类别 |
| 上游 500 | 夹具按标记返回 500（仅命中 native 任务请求） | 审计 `unknown`；**有**服务端实收；账本 `unknown`；非 `dispatched`；`failureCode` 为代码形且不含上游原文 |
| 预发送资源拒绝 | `tinyBudget` + 目标预算 1（契约要求 ≤ 代理上限） | 审计 `not_sent`；**无**服务端实收；账本 `not_sent` 或未入账；拒码保留（`MODEL_BUDGET_*`）；上限 48000 暴露 |
| 发送后取消 | 夹具实收后挂起，客户端 cancel | 审计 `unknown`；**有**服务端实收；账本 `unknown`；`cancelRequested=true`；实收过的调用无 `not_sent` |

| 套件 | 结果 |
| --- | --- |
| 受影响单测（收尾/提炼/成长/评估/定点/后台） | **28/28** |
| 产品定向（聊天 / owner API / 审批续跑 / 成长 2 / 提炼 3 / 审计关联） | **9/9，0 skip** |
| 计费 / 账本 / 官方档 / 权限原契约 | **31/31** |

## 三、坐标

- 分支 `c/c-reliable-closeout-04`；HEAD `fcf8eb4fd71b84ee7d58fbcbdfbdf324ff9b058b`
- Tree `2033b9f63fb7eacdcd655d967ca61f94305e3904`；1850 文件；**直接父 `19f3e868`**（单父）
- 改动 5 文件 +263/−35；树内临时文件 **0**；bundle 克隆校验一致
- 取代：`c/c-reliable-closeout-03 @ 369f77d1`（不进入重复验收）

## 四、如实遗留

1. **历史根因仍未知**：历史账本与未知预留未动、不补写推测；B0/B2 仍需现场证据定性。本轮只保证**今后**同类失败可区分（not_sent / anonymous→unknown / dispatched）。
2. 观察到的既有保护行为：**未知成本的结算会冻结 trial 账本**（本轮第④场景起初因此被 `MODEL_BUDGET_FROZEN` 挡住）——未改动该策略，测试改用独立实例隔离。
3. `unknown` = 已越过发送边界但无有效回执/成本未知（保守）；`dispatched` 的凭证是账本回执（tokens+upstreamId），不宣称语义采用。
4. 非账本旧路径（无 trial 的 Hermes/直连）保持原契约：拿到真实响应即 `dispatched`，其余保守。
5. 语义采用仍 `unknown`；适用性仍粗检索、效用仍 `unverified`；桥守卫 `f556929` 仍冻结。

## 五、边界

生产唯一坐标以 Z 实际 `Z5.4.4@dd052801` 为准；旧池 1–7 封存未重启，风险 6,662,096μ、剩 3,337,904μ 不动；学习关闭、自动部署暂停、D 暂停；零真实请求、无新池、未新增框架、未扩检索、未重新提炼。
