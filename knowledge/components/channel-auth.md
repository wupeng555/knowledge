---
id: pubgm/components:channel-auth
type: component
title: 各渠道授权差异与入口位置
applies_to: {project: PUBGM, platform: Android}
tags: [auth, channel, more-panel]
evidence: [env:PUBGM_AI_CONTEXT, user-confirm:2026-12-07, ab_results/20261207_115002]
confidence: high
last_verified: 2026-12-07
owner: migrator
---

渠道入口位置：登录页底部直接展示部分渠道，其余渠道在 More 面板中，进入 More 后必须左右滑动到列表末端逐一查找，不要只看第一屏。QQ 入口在 More 面板内，需要左右滑动才能找到（2026-12-07 人工确认）。已观察到的面板渠道（按出现顺序）：Facebook、VKontakte、Twitter、Discord、游客、QR Code、WhatsApp、TikTok、Apple。

Google渠道：登录会弹出Google账号选择器页面，选择列表中第一个测试账号，不要点击再添加一个账号。Facebook渠道：登录在应用内WebView完成，可能弹出继续以XXX身份登录点击继续，弹出Cookie同意弹窗点击允许必要Cookie或关闭。QQ渠道：跳转到QQ APP或内置WebView授权页，弹出授权已过期点击重新授权，弹出协议更新点击同意，弹出滑块验证完成验证，授权页面点击授权并登录。微信渠道：跳转微信APP授权页，弹出重新授权点击确认，弹出隐私政策更新点击同意，点击允许完成授权。Discord/Twitter/VK/TikTok/WhatsApp渠道：弹出权限请求统一点击允许。
