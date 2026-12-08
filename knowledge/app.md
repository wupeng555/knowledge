---
id: pubgm/app
type: app
title: 项目级通用规则
applies_to: {project: PUBGM, platform: Android}
tags: [global, rules]
evidence: [env:PUBGM_AI_CONTEXT]
confidence: high
last_verified: 2026-12-07
owner: migrator
---

PUBGM国际版三方渠道登录测试全局规则。通用规则：所有操作都在PUBG MOBILE游戏内完成。操作时避开屏幕边缘防止触发系统返回手势。输入完成后如果键盘未关闭，按返回键或点击收起按钮关闭键盘。遇到任何弹窗先阅读内容再决定操作，不盲目关闭。登录页底部有两个复选框（我已确认同意隐私协议、我已详细阅读并同意用户协议），如果登录按钮点击无反应或提示需要先同意协议，先勾选这两个复选框再继续。授权或加载过程超过30秒则重新尝试当前步骤。渠道入口是否展示与设备是否安装该 App 不是简单对应关系：某渠道入口没出现时，先确认该 App 是否安装、再判断是否属于产品缺陷，不要仅凭“未安装”就断言渠道不展示。
