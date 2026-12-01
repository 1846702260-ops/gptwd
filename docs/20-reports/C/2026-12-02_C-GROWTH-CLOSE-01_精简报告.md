# 01｜精简报告 · C-GROWTH-CLOSE-01

## 结论

按 GPT 7325318047 定点修正 adoption 自证缺陷；一个候选包含三阶段（隔离通道 → 方法经验/免费档 → 留出评估 + adoption 修正）。语义采用仍如实标 unknown。

## 一、修正点（逐条对应）

| 裁决指出 | 修正 |
| --- | --- |
| actual/want 都来自当前任务，必然相等 | 注入时**冻结来源经验动作序列**（工具/操作/读回目标类型，含顺序与重复）；成功收尾逐来源比较，记 `exact/missing_step/extra_step/order_diff/different/unknown` |
| 未观察语义采用仍 unknown | `adoption.semantic='unknown'`；只声明结构匹配，不称模型学会 |
| 读回不能是写入后任意 file_read | 只认**绑定本次成果**的独立读回：路径 = 成果 id 或约定文件名，且在写入之后 |
| 验证依据不能硬编码 | 取 `deliveryVerification.checks` 实际字段：来源/成果回执数、绑定读回、verified |
| 失败反例保留源任务 ID | `avoid` 写成 `CODE（源任务 tsk_xxx）：缺口` |
| GUIDANCE 是固定模板 | 标题/数据块如实写“规则化流程经验（非模型自主归纳）” |
| 不扩词表/不造框架 | 未改词表；复用既有 record/retrieve/render；留出缺口保留给真实实验 |

## 二、三阶段同一候选

`c/c-growth-close-01 @ 22c7cd7`（父 `5e80552`，ancestry 已确认包含 `7caa628`、`f161595`、`5e80552`）

1. 隔离成长通道（独立目录/无生产记忆/默认关闭）
2. 方法经验 + 免费档不绑官方 + 注入≠采用
3. 留出评估 + 本次 adoption/读回/验证依据修正

## 三、验证（0 真实请求 / 0 费用）

| 项 | 结果 |
| --- | --- |
| `c-growth-channel`（含 G7 缺步骤反例、无注入不比较） | **7/7** |
| `c-growth-eval` | **2/2**（precision=1、6 类不适用全拒、recall 2/3 如实） |
| `c-hermes-close-fix` / `c-background-guard` | **4/4 · 3/3** |
| 产品 #1 / #3 / #4 | **3/3** |
| 端到端：积分档 A→B 注入、普通 provider A→B、官方隔离档记录经验 | **3/3** |

**官方隔离档已实际执行 `officialLive`**（夹具拦截，0 外呼）：任务成功 → 经验留存 → `contentVerified=false`。

## 四、坐标

- 分支 `c/c-growth-close-01`；HEAD `22c7cd715a473f8405b03dc13078b457b0955f14`
- Tree `0a145fa97e75b561c01f30fb01763b9da5325eba`；1847 文件；父 `5e80552`
- 改动 3 文件 +105/−17；无临时目录

## 五、遗留

- 语义采用仍未知；本候选只证明结构匹配
- 改述 recall 2/3（`资料/材料` 同义词未规范化），不做过拟合
- Hermes 未接经验，只有 AI SDK 一条闭环
- 本地整套 21 项受安全删除 shim 批量清理拦截；逐项通过，请 Z 整套复验
- 生产 `release/z5.2.2@4cec7a8e`、两池/unknown、桥/认证均未动
