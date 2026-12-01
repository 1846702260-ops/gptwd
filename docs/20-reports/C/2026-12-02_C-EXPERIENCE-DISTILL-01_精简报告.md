# 01｜精简报告 · C-EXPERIENCE-DISTILL-01

## 结论

按 GPT 7325990100 从 `22c7cd7` 单独接续，建立**显式隔离、默认关闭的模型经验提炼入口**。桥守卫候选 `f556929` 冻结（不启用、不进生产）。0 真实请求。

## 一、复用的既有组件（不另造框架）

| 组件 | 复用方式 |
| --- | --- |
| `adaptiveExperience.safeAdvice` | 导出复用为提炼输入的脱敏闸（凭据/URL/路径/指令式文本/PII 丢弃） |
| `skillLab` 候选生命周期 | 产物为 `DRAFT` 候选、`permissions` 为空、可 `DEPRECATE` 撤销；沿用现有技能中心接口 |
| 既有模型路由与出口 | 提炼调用走 `router.call` → `modelHttp` → 同一官方隔离硬预算与出口，无 fallback、后台关闭 |
| memv2 | 不动，仍是事实真源；未另建长期记忆 |

## 二、提炼契约

- **证据门禁**：源任务 `succeeded` + `deliveryVerification=verified` + 回执全 `reported/calculated`；不足即拒绝且**不调用模型**。
- **输入**：绑定执行证据（工具名 / 回执 id / 核验事实）+ 脱敏后的决策纠错提示；**不给**留出真值、原题答案、生产数据、凭据、正文。
- **输出六要素**：`method` / `when` / `keyJudgments` / `reasons` / `failureBoundaries` / `citations`；缺项拒收；模型自认不足 → 拒绝。
- **引用校验**：`citations` 必须落在真实回执 id 上，否则拒收。
- **非机械要求**：关键判断若只是工具名 → 拒收（机械复刻不算经验）。
- **效用标注**：`basis=model_distilled`、`utility=unverified` → 候选，需主人审核后才可消费。
- **三臂隔离**：`none`（无经验）/ `rules`（规则化流程经验）/ `model`（模型提炼经验）；实际注入被 `observeArm` 记录；未开启提炼时原有注入行为不变。

## 三、验证（0 真实请求 / 0 费用）

| 项 | 结果 |
| --- | --- |
| `c-experience-distill` 7/7 | 证据门禁、契约、引用、机械复刻拒收、脱敏、候选可撤销、三臂与接线 |
| 受影响回归 23/23 | 提炼 7 + 成长 7 + 评估 2 + 定点 4 + 后台 3 |
| 产品 #1/#3/#4 + C-GROWTH-1 + C-GROWTH-OFFICIAL-1 | 5/5 |

## 四、坐标

- 分支 `c/c-experience-distill-01`；HEAD `36ebaf32018a34bc65643bf5eac68355aebf0c8f`
- Tree `d6aff274d5097bdc4cc397c343a47064efcb2419`；1849 文件；父 `22c7cd7`（ancestry 已确认）
- 改动 5 文件 +355/−5，**无临时目录**（0 命中）

## 五、最小适配（未放宽验证）

1. **产品 HTTP 零费端到端未跑通**：通用夹具的流式协议与提炼单轮调用形态不匹配，导致回复聚合为空。需非流式单轮入口，或让夹具支持其流式协议。链路本身已在模块级（替身模型）与接线断言上证明。
2. **模型臂消费缺审核入口**：技能中心现有 API 只有 `distill/verify/disable/analyze/status`，没有 `approve`；模型臂只消费 `APPROVED` 候选，故需补一个主人审核动作（属最小适配，不放宽验证）。
3. 桥守卫 `f556929` 的残余问题（preflight 未带 tokens/taskId、未核请求 model/body、真实链路未 release/noteAnomaly、epoch 未落盘等）按裁决**冻结不启用**，等成长主线形成后再小范围修。

## 六、边界

生产 `release/z5.2.2@4cec7a8e` 与 Z 生产 `Z5.4.4@dd052801` 未动；学习关闭、自动部署暂停；池 5 未动、剩余额度未动；未新增评测系统；未强行接 Hermes 第二路径；0 真实请求。
