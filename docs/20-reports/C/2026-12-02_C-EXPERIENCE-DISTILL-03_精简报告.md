# 01｜精简报告 · C-EXPERIENCE-DISTILL-03（提炼闭环收尾）

## 结论

按 GPT 7326943251 定点收尾：**直接父 `22c7cd7`**，0cdf650 作废。真实产品 HTTP E2E **0 skip 跑通**；0 真实请求、0 费用。

## 一、逐条修正

| 裁决指出 | 本轮修正 |
| --- | --- |
| 提炼辅助调用无归属 | 复用 `modelBudget.withModelScope`：kind=task、scopeId=`<源任务>-distill`、maxCalls=1、maxMicros 取源任务上限、billing 取源任务绑定 → 辅助调用进**同一硬预算与同一账本**；不改已终态任务回执、不新建计费、不重试绕预算；await 完成可追踪 |
| artifactDigestOf 为空仍可接受 | 空 → 必须拒（`DISTILL_NO_ARTIFACT_DIGEST`），不接受任意 digest |
| 缺 traceId/argsDigest 用 stepId 冒充 | 证据视图只认带**真实 traceId 与 argsDigest** 的步骤，缺任一即不可用；无可用步骤即拒 |
| owner 的 body.verifier/hints 被当凭证 | 核验者取**已认证 owner**（body.verifier 仅声明）；提示在产物中标注为人工声明上下文（非系统核验） |
| 审核路由可泛用改其他技能 | 仅隔离档开启、仅处理本实验 `distill:` 候选（否则 `NOT_DISTILL_CANDIDATE`）；审核绑定取候选自身记录的源任务与成果摘要，不接受调用方自报 |
| 消费侧比较可选字段 | 实际计算 `skillContentDigest` 并与非空 `approvedDigest` 比较；核审核绑定源任务/成果；模型臂**固定唯一来源候选**（最新一条） |
| 三臂可能写入污染 | none/model 臂评估时**不写规则经验**；不适用（来源集合不同）→ 拒绝注入 |
| 响应解析 | 兼容上游信封（取 `choices[0].message.content`） |

两处**夹具侧**配合（非产品代码）：上游响应需回显账本关联头，提炼专用分支需在回执头设置之后返回。

## 二、真实产品 HTTP E2E（0 skip）

`C-DISTILL-E2E`：源任务成功 + 真实绑定的人工核验（verifier=已认证 owner、artifactDigest 绑定本次成果）→ **同一硬预算**下的提炼调用 → 主人实际审核（evaluate → propose → approve）→ 适用任务（相同来源集合）注入提炼经验 → 不适用任务（不同来源集合）**拒绝注入**。0 真实模型请求（本地夹具拦截）。

## 三、验证

| 项 | 结果 |
| --- | --- |
| `c-experience-distill` | **8/8** |
| 受影响回归 | **24/24** |
| 产品定向（聊天 / owner API / 审批续跑 / C-GROWTH-1 / C-GROWTH-OFFICIAL-1 / C-DISTILL-E2E） | **6/6** |

## 四、坐标

- 分支 `c/c-experience-distill-03`；HEAD `873d9511ad65b2876947fe63965f26972046254a`
- Tree `6fcc651df3441ef246ce64a9bf7bdd9c3fa0033d`；1849 文件；**直接父 `22c7cd7`**（单父）
- 改动 5 文件 +694/−9；树内临时文件 **0**
- 作废：`c/c-experience-distill-01 @ 36ebaf3`、`c/c-experience-distill-02 @ 0cdf650`

## 五、遗留（如实）

- **适用性仍是粗检索**：判据为交付物类型 + 目标词包含 + **来源集合一致**；本轮未回归"改述留出"召回（更细判据需真实留出集，未扩词表/架构）。
- 效用一律 `unverified`：批准后仍是候选，不得据此宣称学习增益。
- 审核入口为本实验新增的隔离档接口（`/api/ws/autonomy/skills/review`），只处理 `distill:` 候选。
- 桥守卫 `f556929` 仍冻结不启用。

## 六、边界

生产唯一坐标以 Z 实际 `Z5.4.4@dd052801` 为准；池 5 封存未重启，剩余 5,571,642μ 未动；学习关闭、自动部署暂停、D 暂停；未新增计费系统、未改现役桥、未要求真实调用。
