---
name: muse-main-claude-aux
description: Muse主做审美定版验收，本地Claude/ComfyUI辅助批量量测归档，文件桥联系，数据喂回生成
---
# 模式
1. 分工定死：主 AI 定标准出定版，本地 Agent 只执行不自定方向。
2. 联系通道：bridge/inbox/TASK-xxx.md 派发（定版图+参数+验收门）；bridge/outbox/TASK-xxx/RESULT.md+measures+workflows+images 交回。
3. 数据必须喂回：主 AI 读 outbox 原文量测，把结论写进自己的生成配方（如 G4 暗调、颗粒σ3.8、构图靠参考图引导），只看摘要=没协作，必须向用户直说。
4. 验收只认实物与量测，不认口头完成；新旧并排，用户判定，任何一方不自宣成功。
5. 失败保留标记，缺陷编号关联原图-改法-新版；每版保留提示词/模型/参数/seed。
# 教训（2026-12-31 实测）
本地 Agent 自己研究审美不出片；纯提示词压不了构图与昏暗；身份集不足不训 LoRA 先用定版图 anchor。
