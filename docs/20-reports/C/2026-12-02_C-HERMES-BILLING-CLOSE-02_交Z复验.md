# 02｜交 Z 复验 · C-HERMES-BILLING-CLOSE-02

**唯一候选**：`c/c-hermes-billing-close-02 @ b1a3a9df` / Tree `aa0ffc8a` / 1844 文件 / 父 `70f7865`

## 请复验（与父同环境）

1. **原 11 项失败**：`node --test test/autonomy/native-work-product.test.mjs`，期望恢复 21/21（Hermes 项按你的镜像不跳过）。
2. **新增 C-FIX-1**：旧积分 HTTP 审批 → 续跑 → 成果落盘 → `deliveryVerification.state==='verified'`。
3. **新增 C-FIX-2**：官方货币同一链路；断言账本出现 `calculated` 回执。你环境有官方 TLS 夹具，应实际执行而不是跳过。
4. **后台阻断**：隔离档提交 `kind='learning'` 应返回 `LEARNING_TASK_NOT_AUTHORIZED`；启动日志应显示后台自动生成已关闭；`allowReviewTasks=true` 时复核仍可建（将来显式授权不被写死禁止）。

## 修复点（便于对照 diff）

- `nativeWork.js:553`：`knownState` → `knownReceiptState`（严格成功状态）
- `index.js`：隔离档 `submitTask` 的 kind 授权闸
- `learning.js`：`allowDiscover` 闸（三条入口共用）
- 测试：`c-hermes-close-fix.test.mjs`（4 项）、`native-work-product` 增加 C-FIX-1/2

## 注意

- 本地整套跑不完是删除 shim 的 `SAFE_DELETE_BULK_CONFIRM_REQUIRED`（`hookFailed`），不是产品失败；逐项跑已通过。
- 未改计费、预算、审批门禁、生产配置；0 真实请求。
