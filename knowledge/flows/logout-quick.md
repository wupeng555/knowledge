---
id: pubgm/flows:logout-quick
type: flow
title: 登出快捷路径（登录用例自愈用）
applies_to: {project: PUBGM, platform: Android}
tags: [logout, self-heal]
evidence: [env:PUBGM_AI_CONTEXT]
confidence: high
last_verified: 2026-12-07
owner: migrator
---

登出路径：大厅右下角仓库文字右边有向上箭头，点击展开右侧功能菜单，菜单中点击设置，设置页面的账号信息页签左下角是退出登录按钮，点击后弹出提示框，勾选登出所有设备复选框，点击确定。
