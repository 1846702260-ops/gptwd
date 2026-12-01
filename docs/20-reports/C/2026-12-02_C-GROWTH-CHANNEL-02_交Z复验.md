# 02｜交 Z 复验 · C-GROWTH-CHANNEL-02

**坐标**：`c/c-growth-channel-02 @ 7caa628` / Tree `4ce1b21` / 1846 文件 / 父 `d789f2b`

## 请验

1. `c-growth-channel`：6 项全过。重点看经验里是否有 `when/actions/verification/avoid`，而不是只有工具名。
2. 改述留出：把目标换成同义说法（"把两份设备记录读完，整理成报告文档"），应命中；同目标但改成 `.csv`、或去掉写入工具，应分别拒绝 `deliverable_mismatch` / `tool_mismatch`。
3. 反例：先跑一个失败任务（缺来源读回），再跑成功任务；成功经验 `avoid` 应含真实错误码；无失败样本时写"不编造"。
4. 注入 ≠ 采用：`GET /api/ws/autonomy/growth` 里 `adoption.mode=structural`、`semantic=unknown`；不要把它当"模型学会了"。
5. Hermes：确认 `nativeAgent.experience` 只在 AI SDK 段；Hermes 仍走显式 `skillIds`。本候选只完成一条闭环。
6. 原 23 项：定向 13/13 + 产品 #1/#3/#4 已过；整套请在你的 rootless 环境复跑，期望不回退。

## 开关（默认关）

```json
"autonomy": {
  "growthLab": { "enabled": true, "ttlDays": 7, "minOverlap": 0.3 },
  "nativeAgent": { "growthExperiment": true }
}
```

不要打开 `nativeAgent.learn` / `hermesHome`；官方档会拒绝启动。
