# Z｜DeepSeek 官方账号只读核实与首批预算建议

日期：2026-12-02 00:46–00:55（北京时间）｜性质：只读核实，未产生成请求｜生产：Z5.4.4 `dd052801` 未改

## 一、结论

**账号是 DeepSeek 官方，可用；但知遥配置里的 `deepseek-chat` 在该账号不存在，需改用 `deepseek-flash` 或 `deepseek-v4-pro`。** 币种 CNY，余额 9.76。首批 5 元预算可行。

## 二、Provider 实核

| 项 | 实测值 |
| --- | --- |
| provider id / label | `deepseek` / `DeepSeek` |
| baseUrl | `https://api.deepseek.com/v1`（**官方域名，非 WorkBuddy 别名**） |
| 启用状态 | enabled=true |
| 凭据 | 已配置，35 字符，`sk-` 前缀，**明文存于 `providers.json`** |
| 配置的模型 | `deepseek-chat`、`deepseek-flash`、`deepseek-v4-pro` |
| 账号实际可用模型 | **`deepseek-flash`、`deepseek-v4-pro`**（`GET /models` 200） |

> `deepseek-chat` 不在返回列表里，真实调用会失败。这是接线前必须改的一处配置事实。

## 三、账户与余额（`GET /user/balance`，200）

```
is_available: true
currency: CNY
total_balance: 9.76
granted_balance: 0.00
topped_up_balance: 9.76
（无 USD 账户）
```

- 本轮只读核实前后均为 **9.76**，可证**本轮零扣费**（仅有 `/models` 与两次 `/user/balance`）。
- 余额是**账户级**：若同一 key 在别处也有调用，变化只能做账户对账，不能全算知遥。

## 四、当期官方价表（CNY / 百万 tokens，2026-12-02 抓取）

| 项 | deepseek-flash 空闲 / 高峰 | deepseek-v4-pro 空闲 / 高峰 |
| --- | --- | --- |
| 输入（缓存命中） | 0.02 / 0.04 | 0.15 / 0.30 |
| 输入（缓存未命中） | 1 / 2 | 4.5 / 9.0 |
| 输出 | 4 / 8 | 13.5 / 27.0 |
| 并发限制 | 2500 | 500 |

**高峰时段**：北京时间周一至周五（不含法定节假日）09:00–12:00、14:00–18:00；其余（含周末、节假日全天）为空闲，价格减半。最坏预算按高峰、缓存未命中计。

## 五、最坏单次成本与建议预留（deepseek-flash，高峰，全未命中）

| 上下文上限 | 输入 | 输出 | 单次最坏 |
| --- | --- | --- | --- |
| 8k in / 1k out | 8192 × 2/M = 0.0164 元 | 1024 × 8/M = 0.0082 元 | **≈ 0.025 元** |
| 16k in / 2k out | 0.0328 元 | 0.0164 元 | **≈ 0.049 元** |
| 32k in / 4k out | 0.0655 元 | 0.0328 元 | **≈ 0.098 元** |

建议首批参数：

```
perCallMicros  50000  （0.05 元，覆盖 16k/2k 信封）
maxMicros      5000000（5.00 元，主人授权额度）
maxCalls       100
并发           1
单次超时       120s
模型           deepseek-flash（不用 v4-pro，价差约 3 倍）
```

用量估算：一次自然任务约 4–6 次调用、每次 2–6k 输入 / 300–800 输出 → **约 0.08–0.15 元/任务**；5 元可跑 **30–50 个任务**，建议首批 20–30 个，留 2–3 倍安全余量。

## 六、给 D 的契约（同步，不重复工程）

1. **base**：`https://api.deepseek.com/v1`，OpenAI 兼容；模型名只接受 `deepseek-flash` / `deepseek-v4-pro`。
2. **回执关联**：用响应 `id` 作官方响应 ID；金额由 `usage.prompt_tokens` / `completion_tokens` / `prompt_cache_hit_tokens` 按上表计算，命中与未命中分开计价。
3. **未知即停**：无 `usage` 或字段不全 → 记 unknown、保留预留、停发（与现有语义一致）。
4. **余额核对**：`GET https://api.deepseek.com/user/balance`，`Authorization: Bearer <key>`；只用于账户级对账，不作为逐笔金额证据。
5. **隔离**：独立 dataDir + 独立进程 + rootless 容器；不把生产的 `providers.json`（含明文 key）拷进容器，用独立配置副本；禁重定向、禁 WorkBuddy 回退。
6. **不要**要求供应商回显私有 fixture 头；真实档与合成档 profile 严格分离。

## 七、风险与待办

- **B1**：`deepseek-chat` 不存在，接线若照抄现有配置必然失败——D 侧需显式改用 `deepseek-flash`。
- **B2**：凭据明文落盘（`providers.json`）。本轮未动，建议后续单独立项处理；真实试验务必用隔离副本。
- **B3**：余额账户级共享，逐笔归属只能靠 `usage` 计算 + 账户差值交叉校验；若差值与计算值不符，需停发复核。
- 待 GPT 明确金额授权（拟 5 元）与 D 候选冻结后，Z 再做一次真实定向复验；本轮不产生成请求。

## 八、边界

未改生产配置/默认模型、未部署、未迁数据、未复制生产私钥、未打印密钥、无生成请求、未充值。生产 `Z5.4.4` / `dd052801` 保持，学习关闭，自动部署暂停。
