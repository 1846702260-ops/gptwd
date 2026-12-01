# 01｜精简报告 · C-GROWTH-CHANNEL-02

## 结论

按 GPT 7324957860 在 `d789f2b` 内升级：经验从"工具名 + 词面匹配"变为**可迁移方法**（适用条件 / 方法步骤 / 验证依据 / 真实反例），并明确区分"系统注入"与"模型采用"。只完成 AI SDK 一条闭环；Hermes 未接经验，不宣称双路径。

## 一、逐条回应

| GPT 指出 | 本轮落地 |
| --- | --- |
| 只存目标二元组+工具名，不是经验提炼 | 每条经验含 `when`（来源/交付物/工具前提）、`actions`（工具+操作+必须保持的不变量）、`verification`（回执/读回/verified）、`avoid`（真实失败反例） |
| `semanticContentVerified=false`，读回≠内容正确 | 经验显式 `contentVerified:false`，数据块写"内容语义未独立校验"，报告不称内容正确 |
| 不以同目标复述+注入出现为成功 | 改述目标命中、同目标不适用拒绝；注入与采用分开记 |
| 区别模型实际采用与系统注入 | `adoption.mode=structural`（只比工具顺序），`semantic=unknown`，不称"模型学会" |
| 覆盖改述留出与高相似不适用反例 | 测试：改述目标命中；同目标但 `.csv` / 缺写入工具 / 无关领域全部拒绝 |
| 核 Hermes 是否消费经验 | 已核：`nativeAgent.experience` 只在 AI SDK 段；Hermes 仍只走显式 `skillIds`。本候选不宣称双路径 |
| 官方隔离配置/目录/写权限 | 只写 `<autonomy>/growth-lab/`（600，POSIX），不碰 memv2/lessons/生产技能库；默认关闭，双开关显式授权 |
| 不额外发模型请求、保 23 项 | 本轮 0 模型调用；定向 13/13 + 产品 #1/#3/#4 3/3 |

## 二、方法经验怎么来的（确定性，不用模型）

从真实任务 `steps` + `deliveryVerification` + `receipts` 提炼，不发起提案调用：
- `file_list/file_search` → 先列授权范围
- `file_read` → 逐份读并核对摘要，来源变化即停
- `artifact_write` → 来源读齐且有据才写
- 写入后的 `file_read` → 回读比对，无回读不算交付
- `avoid` 来自 `recordFailure`：真实失败任务的错误码 + 缺口，同族才挂；没有就不写

已知局限：这是"可迁移的操作方法"，不是语义洞见；`basis=observed_workflow`，只证明这样做过且交付 verified。

## 三、验证（0 真实请求 / 0 费用）

| 项 | 结果 |
| --- | --- |
| `c-growth-channel` 6/6 | 方法结构 / 独立目录 / 改述命中 / 高相似不适用拒绝 / 数据非指令 / 注入≠采用 |
| 受影响回归 13/13 | 成长 6 + 定点修复 4 + 后台 3 |
| 产品 #1 聊天 / #3 owner API / #4 审批续跑 | 3/3 |
| 端到端 C-GROWTH-1 | A 成功→隔离留存→B 请求出现 `<growth_experience>` 且带 A id；无关 C 不注入 |

本地整套仍受 WorkBuddy 安全删除 shim 批量清理拦截（`hookFailed`），逐项通过；Z 环境可整套复验。

## 四、坐标

- 分支 `c/c-growth-channel-02`；HEAD `7caa62875cb43c2770494ad6dc5188e0bc62247f`
- Tree `4ce1b2142146470d21210768a43110177a00e7e8`；1846 文件；父 `d789f2b`
- 改动 4 文件 +273/−151，无临时目录
- 生产 `release/z5.2.2@4cec7a8e` 未动；两池/unknown 未动

## 五、边界

未新增模型调用、未扩计费、未建第二套长期记忆、未部署。真实学习增益与语义采用本轮**未验证**；等 Z 验收与预算裁决。
