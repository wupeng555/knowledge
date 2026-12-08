---
id: pubgm/candidates/20261207-qq-icon-missing
type: page
title: 登录面板滑动后未见 QQ 入口（待人工核实）
applies_to: {project: PUBGM, platform: Android}
tags: [login, qq, icon, more-panel]
evidence: [ab_results/20261207_115002/B_scoped/r1/PUBGM_Android_QQ登录, run:20261207123731-b36bac26]
confidence: low
owner: auto-debug
status: candidate
---

## 观察（2026-12-07，scoped 对照组 3 次尝试均未找到 QQ 入口）

AI 在 More 面板及左右滑动后看到的渠道依次为：
VKontakte / Twitter / Discord / 游客 / QR Code / WhatsApp / TikTok / Apple，
未出现 QQ 企鹅图标或"QQ"文字入口。

## 但同日 A 组（全量上下文）QQ 登录 1/1 通过

说明 QQ 入口**存在但可能出现位置不稳定**（面板滚动位置、排序随机），或全量上下文的
"QQ 渠道存在"信息增强了模型坚持查找的倾向。

## 待核实

- [ ] 人工查看 A 组 QQ 通过那次的原生报告截图，确认图标实际位置；
- [ ] 若 QQ 入口依赖特定滚动深度，把"QQ 在 More 面板的第 N 屏"写入 components/channel-auth.md；
- [ ] 若 QQ 入口已从登录页移除，改用"未安装QQ-渠道不展示"式断言（与旧框架一致）。
