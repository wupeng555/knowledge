---
id: pubgm/components:reward-popup
type: component
title: YOU GOT 奖励页特殊处理
applies_to: {project: PUBGM, platform: Android}
tags: [reward, popup]
evidence: [env:PUBGM_AI_CONTEXT]
confidence: high
last_verified: 2026-12-07
owner: migrator
---

【YOU GOT / 奖励领取页特殊处理】如果页面底部出现"点击任意区域继续"提示文字：直接点击该提示文字区域本身，不要点击屏幕中央。点击后等待2秒观察页面是否关闭。连续2次无效则改为点击屏幕顶部状态栏附近或底部导航栏附近等远离画面中心的边缘区域。禁止连续点击屏幕中央（容易触发子页面跳转陷入循环）。
