---
id: pubgm/flows:lobby-entry
type: flow
title: 登录后进入大厅的过渡与异常处理
applies_to: {project: PUBGM, platform: Android}
tags: [lobby, transition]
evidence: [env:PUBGM_AI_CONTEXT]
confidence: high
last_verified: 2026-12-07
owner: migrator
---

登录后到大厅的常见场景处理：如果误入对局战斗界面，点击右上角齿轮图标进入设置，点击 返回大厅 退出对局。如果弹出恭喜你完成第一场战斗或地区选择弹窗，点击 确定。如果进入创建角色界面，保持默认外观不做修改，昵称已默认填写，直接点击右下角 完成创建。如果提示这个名字已经被使用了，下方会弹出推荐昵称列表，点击任意一个推荐昵称右侧的 使用 按钮，再点击 完成创建。以上处理完成后才算真正进入大厅。
