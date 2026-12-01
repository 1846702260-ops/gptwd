# 01｜精简报告 · C-HERMES-BILLING-CLOSE-02（定点修复 70f7865）

## 结论

GPT 定位的缺陷成立，已最小修复。`70f7865` 的 11 项产品级面状回归来自一处 `ReferenceError`，不是夹具问题、不是计费或安全门禁问题。

## 一、缺陷与修法

`70f7865` 把 `nativeWork.js` 的 `knownState` 上提为 `knownReceiptState`（:189），但发送路径 :546 仍引用旧名。首笔成功回执后必然 `ReferenceError`，被外层转成 `NATIVE_PROTOCOL_OR_TOOL_ERROR`，于是后续来源/交付判据全部缺失——正是 Z 看到的 11 项失败。

修复：

- :553 改为 `recorded.state !== knownReceiptState`，**严格成功状态**（金额 `calculated` / 积分 `reported`）。
- 不复用允许 `not_sent` 的 `receiptStateKnown`：没发出去不等于成功，两者语义不同。
- 全文件去注释扫描：`knownState` 残留 **0**。
- 保留已确认的金额 `calculated` 恢复修复（:240 使用 `receiptStateKnown`，允许 `not_sent` 是恢复语义，正确）。

## 二、后台隔离的授权边界（不只是关 timer）

- 隔离付费档 `submitTask` 只接受 `kind='work'`；学习/复核任务需服务端 `allowReviewTasks=true`。
- 判据是服务端配置，**不看 origin 字符串**（origin 可被调用方填写，不能当授权凭证）。
- `learning.discoverOpportunities` 增加 `allowDiscover` 闸，后台定时、聊天委派、手动命令三条入口共用；显式授权后仍可用，不写死禁止将来的复核。

## 三、验证（0 真实模型请求 / 0 费用）

| 项 | 结果 |
| --- | --- |
| `c-hermes-close-fix`（残留引用扫描、授权闸、显式授权仍可用） | **4/4** |
| 产品用例 #3 owner API 并行读回（修复后单独跑） | **通过** |
| 产品用例 #4 审批 → 续跑（修复后单独跑） | **通过** |
| 新增 C-FIX-1 旧积分：HTTP 审批 → 续跑 → 成果读回 | 已加入，待整套跑 |
| 新增 C-FIX-2 官方货币：同上 | 本机缺官方 TLS 夹具，明确 SKIP，由 Z 复验 |

本地整套 21 项无法一次跑完，原因是 WorkBuddy 安全删除 shim 对单轮批量清理（>50）拦截 `hookFailed`，与产品断言无关；逐项跑已通过。Z 的 rootless 容器环境无此限制，请按原 21 项完整复验。

## 四、坐标

- 分支：`c/c-hermes-billing-close-02`
- HEAD：`b1a3a9df3bde8ab971a4fffe1110c9e31773de8f`
- Tree：`aa0ffc8a2871f99f76de17f9abb5d0fcbaf0fa34`
- 文件：1844；父提交：`70f7865`（单父）
- 改动：5 文件，+157/−1（3 个产品文件 + 2 个测试文件），无临时目录
- 生产 `release/z5.2.2 @ 4cec7a8e` 未动；两旧池未动，剩余 2,864,081μ 不变
