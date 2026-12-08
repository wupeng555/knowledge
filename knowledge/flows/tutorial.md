---
id: pubgm/flows:tutorial
type: flow
title: 教程引导遮罩处理
applies_to: {project: PUBGM, platform: Android}
tags: [tutorial, overlay]
evidence: [env:PUBGM_AI_CONTEXT]
confidence: high
last_verified: 2026-12-07
owner: migrator
---

教程引导场景：画面有半透明暗色遮罩覆盖，白色手指图标指向某个控件，并显示提示文字如点击开始游戏、点击下一步、组队冲分、点击仓库等。遇到教程引导说明新手教程正在进行，必须按照提示点击手指指向的控件或提示框中的下一步/确定/继续按钮，直到暗色遮罩消失教程结束，才能继续其他操作。被遮罩挡住的其他图标如仓库箭头、设置按钮等在被遮罩时点击无效，不要反复点击。
