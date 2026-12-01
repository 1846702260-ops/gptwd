# 01｜精简报告 · C-GROWTH-CHANNEL-01

## 结论

按 GPT 7324129111 在 `b1a3a9df` 上接通**最小显式授权成长实验通道**：真实产品任务成功 → 隔离留存经验 → 新任务检索注入；无关/错误经验拒绝。未放开 `learn`/`hermesHome`，未新增模型调用，未重构计费/审批/六核。

## 一、先核原门禁与分流

- 官方隔离档 `index.js:1360` 明确禁止 `nativeAgent.learn` 与 `hermesHome`；
- `nativeWork.js:128` 的 AI SDK 技能自主发现依赖 `hermesHome`，Hermes 经验走显式 `skillIds`，**两条分流不同**；
- 因此不打开旧门禁，而是在既有 `nativeAgent.experience(task)` 注入点旁接一个**独立隔离**通道。

## 二、实现（新 `growthLab.js`）

| 约束 | 落地 |
| --- | --- |
| 隔离独立库 | 只写 `<autonomy>/growth-lab/experiences.json`（600），不碰 memv2 / lessons.jsonl / 生产技能库 |
| 无生产记忆 | 只存任务 id、目标指纹、匹配词元、工具序列、回执数、证据摘要、TTL；不存正文/参数 |
| 后台关闭 | 模块内 0 定时器；仅任务收尾/显式查询时工作 |
| 读写分离 | `record/revoke` 写；`retrieve/render/list` 只读 |
| 来源可追溯 | `sourceTaskId + goalDigest + recordedAt + evidenceDigest + ttlAt` |
| 禁止扩权/执行 | 经验块只是数据，不增工具、不执行命令、不改权限 |
| 统一硬预算 | 本模块 0 模型调用；注入只增加既有请求 token，仍受 sendModel/账本硬顶 |

录用条件：任务 `succeeded` + `deliveryVerification=verified` + 回执全 `reported/calculated`。
检索拒绝：`tool_mismatch` / `goal_mismatch`（Jaccard，防"原目标后追加无关要求"误判）/ `expired` / `revoked`。
显式授权：`autonomy.growthLab.enabled=true` + `autonomy.nativeAgent.growthExperiment=true`，缺一不生效；默认关闭。

## 三、证据（0 真实模型请求 / 0 费用）

| 项 | 结果 |
| --- | --- |
| `c-growth-channel`（只收已验证成功 / 独立目录 / 四类拒绝 / 数据非指令 / 默认关闭） | **5/5** |
| `C-GROWTH-1` 真实产品 HTTP：任务 A 成功→隔离留存→任务 B 请求出现 `<growth_experience>` 且带 A 的 id；无关目标不注入 | **通过** |
| `c-hermes-close-fix` + `c-background-guard` | **7/7** |
| 产品 #1 聊天 / #3 owner API / #4 审批续跑 | **3/3** |

## 四、坐标

- 分支 `c/c-growth-channel-01`；HEAD `d789f2b213f2f7ee07ce78fca1950e01e2ef25c6`；Tree `0892dcae6815025cb4c083d07e9e55d8afb34772`
- 文件 1846；父 `b1a3a9df`；改动 5 文件 +380/−4，无临时目录
- 生产 `release/z5.2.2@4cec7a8e` 未动；两池与 unknown 未动；不开新池

## 五、如实说明

- AI SDK 与 Hermes 仍分流：本通道注入发生在 AI SDK 的 `experience` 文本；Hermes 仍只走显式 `skillIds`，未合并。
- 真实成长效果（是否提高结果/效率）本轮**未验证**，按裁决等预算/安全条件具备后再做。
- 本地整套 21 项仍受 WorkBuddy 安全删除 shim 批量清理拦截，逐项跑通过；Z 环境可整套复验。
