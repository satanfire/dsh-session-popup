# 更新日志

本文件记录本项目的所有重要变更。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.2.0] - 2026-12-13

### 新增

- 系统通知。页面隐藏或窗口失焦时，每条提醒同时发一条系统通知；页面可见且
  有焦点时不发，避免前台双重打扰。
- 通知静音，声音仍由插件自己放。一条会话只留一条通知，新提醒替换旧提醒。
- 点通知打开对应会话；决策在别处被处理时，通知自动撤回。
- 首次点击或按键时申请一次通知权限。未授权、没有该 API 的环境都只是少了
  系统通知，页面弹窗与声音照旧。

## [1.1.0] - 2026-12-13

### 修复

- DSH 0.3.0-rc.1 下插件完全不生效。客户端半读取 `ctx.uiSession.sessionStatus`，
  而该成员自 0.2.2 起是独立服务；`inject` 里只声明 `uiSession` 时 Cordis 抛
  `cannot get property "uiSession.sessionStatus" without inject`，`apply` 随之中止，
  弹窗一次都不会出现。现已声明 `uiSession.sessionStatus`。
- 审批原因在新版是语言映射（`{ en, zh, … }`）。弹窗改为经 Locale 服务解析，
  不再退化成通用文案。
- macOS Desktop 新版只认元素自己声明的窗口区域。遮罩、弹窗、完成卡片、角标
  都加 `data-window-drag-exclude`，点遮罩不会再拖动窗口。
- 弹窗的 Tab 焦点循环此前被临时注释掉，`aria-modal` 与实际行为不符。现已恢复，
  关闭后焦点仍回到打开前的位置。

### 变更

- 声明 `engines.dsh: ^0.3.0-rc.1`。用到的 `uiSession.sessionStatus`、
  `data-window-drag-exclude` 与 `locale.resolveText` 只在 0.3 验证过，
  不再声称支持 0.2.x。
- `dsh.client.inject` 增加 `@deepseek-ai/dsh-client-ui-session-status`，
  它是 `uiSession.sessionStatus` 的提供方。
- 测试依赖升到 React 19。0.2.3-alpha.2 起客户端运行 React 19，测试与线上一致。

## [1.0.0] - 2026-10-30

### 新增

- 内置提示音：需要你处理时三段上行琶音，任务完成时短促琶音。
  用 Web Audio 现场合成，不带音频文件。首次点击或按键解锁音频。

- 智能体需要你决策时，在屏幕中央弹出提示。不自动消失，由你手动关闭。
- 任务完成时，在右上角弹出卡片。到时间自动消失，鼠标悬停时暂停计时。
- 正在查看的会话不再弹大卡片，改在右上角显示小角标。点击角标跳到该会话。
- 中英双语界面，跟随 DSH 语言设置。
- 浅色与深色主题自动适配，颜色全部取主题变量。

### 说明

- 插件不提供设置页，行为由 `client.js` 顶部的常量决定。
- 触发基于状态边沿：同一个事件只提醒一次。
- 页面加载时，仍处于等待状态的决策会照常提示；已完成的历史任务不重播。
- 决策一旦被处理（在任何窗口），对应弹窗自动撤回。

### 刻意静默

- 正在查看的会话完成了，不提示。否则每回复一条消息就冒一次提示。
- 子智能体会话（`origin: 'subagent'`）不提示。它们侧边栏本来就不显示，
  提示交给父会话。

### 修复

- 暗色主题下弹窗背景改为正确的分层底色，不再是中灰色。
- 右上角卡片避让桌面端标题栏，不再压住窗口按钮，也不落在拖拽区。
- 只读的问答回顾卡不再被当成待决策，不会弹出中央窗口。
- 决策被处理时弹窗立即撤回，包括 `pendingInteraction` 变成 `null` 的情况。
- 超出堆叠上限的完成卡片会被真正移除。之前它会留在内存里，等前面的卡片
  到期后带着一段新的倒计时重新出现。
- 弹窗打开时 Tab 不会跑到遮罩后面；关闭后焦点回到打开前的位置。
- 完成卡片出现与消失通过 `aria-live` 播报给读屏。
- 鼠标悬停现在是真正暂停计时，不是重新开始。
- 减弱动效的用户不再看到进度条动画。

[1.2.0]: https://github.com/satanfire/dsh-session-popup/releases/tag/v1.2.0
[1.1.0]: https://github.com/satanfire/dsh-session-popup/releases/tag/v1.1.0
[1.0.0]: https://github.com/satanfire/dsh-session-popup/releases/tag/v1.0.0
