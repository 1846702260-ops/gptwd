# 01｜精简报告 · C-EXPERIENCE-DISTILL-02（自主经验提炼闭环）

## 结论

按 GPT 7326596854 定点闭环，**直接父提交 `22c7cd7`**（不叠加未通过的桥守卫）。代码层闭环完成并单测通过；真实产品 HTTP E2E 已实跑到"源核验 → 绑定成果摘要 → 提炼调用"，在**账本归属**处如实 SKIP（最小适配待做，未放松账本、未伪造通过）。

## 一、逐条修正

| 裁决指出 | 本轮修正 |
| --- | --- |
| 证据只取模型计费 receipt 与工具名 | 执行证据改取 **traceId / argsDigest / 操作**；模型计费回执号不再充当执行证据 |
| delivery verified 被当内容正确 | 必须带 **独立内容核验**（verifier + sourceTaskId + artifactDigest），三者与源任务记录一致；`semanticContentVerified=false` 被尊重 |
| 未传任何判断上下文 | **判断上下文必填**，缺失即拒绝；提示走脱敏闸（凭据/URL/路径/指令式文本丢弃） |
| 六字段只转字符串 | 六要素保留结构；**每条关键判断必须引用真实 trace 证据**，未绑定/引用不实 → 拒收 |
| 未核输出安全 | 产出文本过脱敏闸，出现凭据/路径 → 拒收（不静默丢弃） |
| 自动提炼污染三臂 | 移除任务收尾的自动提炼；只对**指定源任务**提炼 |
| 模型臂无条件取前 2 条 approved | 消费侧核 **owner / digest / 适用性（交付物+目标）/ 撤销**；`observeArm` 只记**实际注入**的 id |
| 未复用审核流程 | 复用 skillLab `evaluate → proposeForApproval → approve`；新增主人审核接口；不自动批准、不宣称效用 |
| 调用需走统一预算/固定模型/无 fallback | 固定模型、**tools 为空**（模型拿不到执行类工具）、走统一出口与硬预算、`await` 完成可追踪 |
| 提交带临时文件、坐标不实 | 候选直接父 = `22c7cd7`；树内临时文件 **0 命中**；diff 相对 `22c7cd7` 完整核对 |

新增接口（均主人专属）：
- `POST /api/ws/autonomy/distill` —— 显式提炼；缺独立核验时回传可绑定的 `expectedArtifactDigest`
- `POST /api/ws/autonomy/skills/review` —— `evaluate / propose / approve / deprecate`

## 二、验证（0 真实请求 / 0 费用）

| 项 | 结果 |
| --- | --- |
| `c-experience-distill` | **8/8**：证据门禁、独立核验三态、上下文必填与脱敏、逐判断绑定、输出安全、skillLab 审核链、消费筛选与实际注入、trace/argsDigest 证据视图 |
| 受影响回归 | **24/24** |
| 产品 HTTP E2E `C-DISTILL-E2E` | 实跑到"源核验→绑定 digest→提炼调用"，在账本归属处 **SKIP**（原因见下） |

## 三、坐标

- 分支 `c/c-experience-distill-02`；HEAD `0cdf650dece5582e196b59007a4cb08341896dbc`
- Tree `abc8ffffa3015902affc20a57db8561dcad2d585`；1849 文件；**直接父 `22c7cd7`**（单父，ancestry 已核）
- 改动 5 文件 +599/−8；树内临时文件 **0**
- 被取代：`c/c-experience-distill-01 @ 36ebaf3`（自动提炼 + 未绑定证据）

## 四、遗留与最小适配

1. **账本归属阻断（真实 E2E 的唯一卡点）**：官方隔离账本按**任务 scope** 预留；提炼调用若作为自由调用发出，账本无法归属 → `MODEL_BUDGET_UNKNOWN` → 拒绝入账。最小适配：**把提炼调用放进源任务的 native scope 与账本 lane**（复用 `runNativeWork` 的 scope），而不是新建计费或放松归属。
2. **适用性判据较粗**：目前按交付物类型 + 目标词首段匹配；更细的适用性需真实留出集验证（本轮不扩评测专项）。
3. **效用未验证**：候选一律标 `utility=unverified`；批准后仍只是候选，不得据此宣称学习增益。
4. 桥守卫 `f556929` 仍冻结不启用。

## 五、边界

生产唯一坐标以 Z 实际 `Z5.4.4@dd052801` 为准（不再沿用 Z5.2.2）；池 5 封存、剩余 5,571,642μ 未动；学习关闭、自动部署暂停、D 暂停；未新建评测系统、未强行接 Hermes 第二路径；0 真实请求。
