# 01｜精简报告 · C-EXPERIENCE-REVOKE-02（单轮内撤销即拒绝未发送请求）

## 结论

按 GPT 7335455569，从 `cce17a5f`（已认可）只补**一个真实边界**：一次 `runNativeWork` 内，旧片段仍会被后续请求带出。本轮把注入身份**按运行固定**，并在既有 `beforeSend` 门禁按**原候选 + 原摘要**复核；撤销/摘要变化/无法确认即拒绝这笔**尚未发送**的请求。零真实请求。

## 一、补的真实边界

| 裁决指出 | 本轮修正 |
| --- | --- |
| `nativeWork` 一次运行固定 `experience`/`injectedSegment`/`instructions`；`sendModel` 每笔重调 `experienceMeta`，但**未在 beforeSend 复核实际旧片段授权** | 新增 `experienceResolve(task, stored)`：一次运行固定**一份注入身份**（规则臂文本 + 模型臂 `candidateIds + approvedDigest`）；instructions、发送审计、门禁共用这一份，不再每笔重选 |
| `index.js` 去缓存后未 pin 会重选最新候选，实际片段与当前 meta 可能不一致 | 审计元数据改用运行固定身份（不再调用选择器）；首次选定后写入 `TaskStore.setNativeExperience`，同 task 恢复/重启沿用，**原候选失效即无经验、不换候选** |
| 需在既有 beforeSend 门禁按权威当前状态复核携带片段 | `experienceAuthorized(choice)` 只查**原候选 id + approvedDigest**：仍 `APPROVED`、摘要仍等于、内容未被改；任一不成立 → `NATIVE_EXPERIENCE_REVOKED` |
| 不要修改已序列化请求体、不要绕预算、不要清空历史 | 门禁在 `beforeSend` 内抛出：请求未发送（`dispatched=false`），账本按既有路径结算 `not_sent`；请求体不动、预算不绕、历史不清 |

**失败如实落审计**：拒绝行 `phase=not_sent`、`failureCode=NATIVE_EXPERIENCE_REVOKED`、`reason=experience_not_authorized`、带真实关联 id、无服务端实收、账本 `not_sent`。

## 二、验证（0 真实请求 / 0 费用）

新增 `C-EXPERIENCE-REVOKE-2`：夹具在**第一笔实收后、响应前**（通过产品 API）撤销候选，同一 run 的下一笔必须被拒。

| 断言 | 结果 |
| --- | --- |
| 到达夹具的请求数 | **1**（第二笔未实收，且第一笔确实携带经验） |
| 审计 | 存在 `not_sent + NATIVE_EXPERIENCE_REVOKED`，带真实 id，`requestTrace` 无该 id |
| 账本 | 该 id 行 `not_sent`（或未入账），不得显示已发出 |
| 判别力 | **摘掉门禁即失败**（第二笔被实收），恢复即通过 |
| 既有 `C-EXPERIENCE-REVOKE-1` | 仍通过（同 task 暂停→撤销→恢复 0 笔新增携带） |

| 套件 | 结果 |
| --- | --- |
| 受影响单测（收尾/提炼/成长/评估/定点/后台） | **28/28**（G6 接线断言更新为 `experienceResolve`） |
| 产品定向（聊天 / owner API / 审批续跑 / 成长 2 / 提炼 3 / 审计关联 / 撤销 2） | **11/11，0 skip** |
| 计费 / 账本 / 官方档 / 权限原契约 | **31/31** |

## 三、坐标

- 分支 `c/c-experience-revoke-02`；HEAD `dab6d3048e0b3ef95f59ba057be58eefbc328f41`
- Tree `312eca9cb14b07889e4143de23f323568621053b`；1850 文件；**直接父 `cce17a5f`**（单父）
- 改动 5 文件 +170/−24；树内临时文件 **0**；bundle 克隆校验一致

## 四、早停（按裁决不再改）

C 夹具 plain/keep 各 5 次调用、第 6 次前契约已成立且 `stopWhen` 生效（上轮已交快照）；本轮未改早停，等 Z 用 7334863037 原夹具核对第 6 次前完整快照，缺条件即合法补读。

## 五、如实遗留

1. 单轮内**已发出**的片段不可撤回；本轮保证的是"下一笔不再发出"。
2. 未改动任务授权、已完成成果、历史证据、核验严格度、预算与账本结算；未新建框架（仅在任务上记一个身份字段）。
3. 语义采用仍 `unknown`；适用性仍粗检索、效用仍 `unverified`；桥守卫 `f556929` 仍冻结。
4. 零真实外呼；池 1–7 封存、风险 6,662,096μ、剩 3,337,904μ 未动；生产 `Z5.4.4@dd052801`、学习关闭、自动部署暂停、D 暂停。

## 六、边界

未开池 8、未真实外呼、未改生产；本候选取代 `cce17a5f` 成为唯一待验候选（`cce17a5f` 本身已被 Z 认可，本候选只在其上加门禁）。
