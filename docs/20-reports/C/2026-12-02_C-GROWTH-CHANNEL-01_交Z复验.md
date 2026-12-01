# 02｜交 Z 复验 · C-GROWTH-CHANNEL-01

**坐标**：`c/c-growth-channel-01 @ d789f2b` / Tree `0892dcae` / 1846 文件 / 父 `b1a3a9df`

## 启用（默认关闭）

在隔离配置的 `autonomy` 段显式加：

```json
"growthLab": { "enabled": true, "ttlDays": 7, "minOverlap": 0.5 },
"nativeAgent": { "...": "...", "growthExperiment": true }
```

启动日志应出现：`[growth] 隔离成长实验室已启用（独立目录，无生产记忆，后台关闭）`。
**不要**为此打开 `nativeAgent.learn` 或 `hermesHome`——官方档仍会拒绝启动。

## 请验

1. 先跑受影响回归：`c-growth-channel`（5）、`c-hermes-close-fix`（4）、`c-background-guard`（3）、产品 #1/#3/#4。
2. 真实产品链路（零费）：任务 A 成功 → `GET /api/ws/autonomy/growth` 应见 1 条带 A 的 `sourceTaskId`；任务 B 同目标 → 首笔请求含 `<growth_experience>` 与 A 的 id；无关目标任务 C → 不含。
3. 错误/无关拒绝：把 B 的工具集改少，或把目标改成无关主题，应分别得到 `tool_mismatch` / `goal_mismatch`。
4. 撤销：`POST /api/ws/autonomy/growth {"id":"gx_...","reason":"owner"}` 后，同目标任务不再注入。
5. 隔离核对：`autonomy/growth-lab/experiences.json` 存在；`memv2`/`lessons.jsonl`/生产技能库无新增。

## 边界

未新增模型调用、未改计费/预算/审批/六核、未部署；真实成长效果等预算裁决后再验。
