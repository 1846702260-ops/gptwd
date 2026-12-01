# 01｜精简报告 · C 两项并行任务

**审批恢复：已修并交 Z。计费 UI：已完成并交 Z。均 0 真实模型请求、0 费用、未部署。**

## 一、审批恢复（优先）

### 复现与判断

先用确定性桩复现 Z 的现场形状（网关首报 `APPROVAL_REQUIRED` → 单子 approved → resume）：**runner 层恢复本身可用**（审批后真执行并到终态）；真实产品服务的既有 approval-resume 用例也通过。所以问题不在 runner 去重，而在接线与口径。

### 四处修复

1. **回调不再挂在聊天委派装配块里。** 原 `onTaskStepApproved` 写在 `createChatDelegate` 的 try 内；委派桥任何一步失败，回调就没赋值，而 `approvals.decide` 只在拿到该函数时才置 `taskStepApproval=true` —— 审批单能批、文件里是 approved，任务却永远 `waiting_approval`。现上移到 autonomy 装配成功后、委派桥之前，且不在同一 try。
2. **`resumed` 不再假阳性。** 原来只要 `resumeTask` 不抛错就报 `resumed:true`，BUSY 排队与 dedup 都被当成"已续跑"。现按 runner 返回的 `started/queued/dedup/reason` 如实上报，HTTP 响应也带 `queued/dedup/reason`。
3. **owner 判断写反已修。** 原 `String(uid) !== 'owner'` 让字面量 owner 能续跑任意人的任务；现只认任务主人本人。审批单本身按 userId 取，跨主体仍拿不到（第二道）。
4. **超时不再静默挂起。** 审批已批但任务窗口/预算过期时，原来静默 return；现落地可见失败终态与原因 `APPROVAL_WINDOW_EXPIRED` / `NATIVE_BUDGET_EXHAUSTED_AFTER_APPROVAL`。**门禁未放宽**：不延长时间戳、不消费过期审批、不重放未知副作用，原审批单证据保留。

### 验证

新增 4 项定向验收（4/4）；审批重试 9/9；web-v1 502 项与基线**逐项相同、零新增失败**（stash 对照）；真实产品服务 `real gateway approval suspends and resumes` 用例通过。

## 二、用量计费 UI

### 后端只读契约

`GET /api/ws/billing/usage?range=today|month|all`，主人鉴权（非主人 403、未登录 401）。

- 生产用量只读本实例 `data/usage.jsonl` 的注入读函数；试验账本只读**本进程已打开**的 ledger，未启用时不扫任何目录
- 余额快照只认已落盘的证据，带来源、币种、查询时间、新鲜度；不探活、不轮询
- 估算区间只在价表有效期内给；实际供应商扣款无逐笔凭证恒 `unknown`
- WorkBuddy 积分与 CNY/USD 独立，不以 token 换算；free/401 不当零
- 不返回账号标签、upstreamId、请求内容；scopeId 只给 8 位前缀

### 前端

复用 API 管理页新增「用量计费」tab（不新增底栏/独立页）：8 张口径卡片 + 按模型/供应商表 + 冻结提示 + 今日/本月/累计。无数据不显示假数字；缓存/费用/任务归属无证据即显示未知；展示层再遮一层 scopeId。手机单列卡片 + 表格横向滚动，≥720px 才并排。

### 验证

后端 8 项路由 + 1 项账本投影；前端 3 项 UI + 全量 421/421 + 构建通过；真实浏览器手机 390px 与桌面 1280px 各 10/10 检查通过（截图在 `evidence/`，数据为**明确标记的合成数据**）。web-v1 后端 502 项与基线同集合（零新增失败）。

## 三、边界

- 审批修复**不改变**预算、账本池、单次消费、撤销与超时门；也不用 HTTP200 代替真实恢复
- UI 不读取另一运行目录、不伪造汇总、不把隔离实验 5 元当生产限额、不做付费探活
- 两项都未部署、未改生产、未恢复自动部署、未恢复历史记忆
