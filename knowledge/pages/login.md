---
id: pubgm/pages:login
type: page
title: 登录页与渠道选择面板（More）行为
applies_to: {project: PUBGM, platform: Android}
tags: [login, more-panel, channel-entries]
evidence: [user-confirm:2026-12-07, knowledge/evidence/20261207-more-panel/]
confidence: high
last_verified: 2026-12-07
owner: human-confirm
---

## 渠道选择面板（More）行为

- 登录页底部直接展示部分渠道，其余渠道在 More 面板中。
- **主页面底部优先展示「近期登录过的渠道」**：某个渠道用过后，它的入口会被提到登录页底部（主页面），这时它**可能不在 More 面板里**。所以判断某渠道入口是否存在，必须先看主页面底部（底部按钮区可能要左右滑动才能看全），再翻 More 面板；只翻 More 会误判"没有入口"。
- **面板的渠道顺序与起点每次随机**：同一断言两次运行看到的渠道列表可能完全不同。
- 检查某个渠道入口是否存在时，必须**左右两个方向都滑到底**，逐屏记录全部渠道后才能下结论，不能只看当前屏。
- **滑动必须落在图标行上**：More 面板的图标带在屏幕中部（约屏幕高度 40%~55%），手指要按在渠道图标上再横向滑动；滑在面板标题栏、面板下方空白或面板外的游戏背景上，列表完全不会滚动。2026-12-07 实测：AI 在面板下方（y≈570）连续横滑 9 分钟，列表纹丝不动，一直在重试。
- 已观测到的面板渠道全集：Play Games(Google)、WeChat、QQ、Facebook、VKontakte、Twitter、Discord、游客、QR Code、WhatsApp、TikTok、Apple。
- WeChat、QQ 在面板内，可能出现在任意一屏（截图证据见 evidence/20261207-more-panel/）。
