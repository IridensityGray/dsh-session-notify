# dsh-session-notify

DeepSeek Harness 的**对话停止提醒**插件。同时开着多个会话时，不用再逐个点开确认进度——
任何会话一停下来，就会弹 Windows 通知、响一声提示音，并在 Harness 窗口右上角显示一张小卡片。

## 五种提醒

| 提醒 | 触发时机 |
|---|---|
| 等你选择 | 助手调用了提问工具，弹出需要你点选的选项 |
| 等你授权 | 权限/审批提示正在等你决定 |
| 已完成 | 一轮任务正常结束 |
| 出错 / 中断 | 本轮以错误结束，或被中止、撞到输出上限 |
| 等你输入 | 会话空闲超过设定时长（默认 5 分钟） |

监控**所有工作区、所有会话**，包括子任务与定时任务会话。

## 安装

```bash
dsh plugin --profile desktop add @iridensity_gray/dsh-session-notify
```

或在 Harness 的**插件**页面选择「添加插件」，填入包名。

安装后刷新页面，侧栏「设置」上方会出现一个**铃铛**（含未读角标），点开即是设置面板。

## 工作原理

提醒的判定运行在 **Host 进程**里，直接监听 `session/event`：

```js
ctx.on('session/event', (session, event) => { /* 折叠事件 → 判定 → 通知 */ }, { global: true })
```

所以通知和声音**不依赖浏览器、不依赖页面刷新**。页面只负责画卡片。

这意味着：

| 场景 | 卡片 | 通知 + 声音 |
|---|---|---|
| 窗口在前台 | ✅ | ✅ |
| 窗口被遮挡 / 最小化 | ❌ 看不到 | ✅ |
| Harness 完全关闭 | ❌ | ❌ |

Harness 关闭后没有任何进程在监听会话，这是架构限制，不是插件缺陷。

## 配置

在 profile 的 `cordis.patch.yml` 里覆盖：

```yaml
- id: session-notify
  name: '@iridensity_gray/dsh-session-notify'
  config:
    completed: true      # 任务完成
    question: true       # 等你选择
    approval: true       # 等你授权
    failed: true         # 出错
    interrupted: true    # 被中断
    idle: true           # 空闲提醒
    idleMinutes: 5       # 空闲多久后提醒
    startupGraceMs: 30000  # 启动宽限期，避免开 Harness 时误报
    whenPresent: true    # 窗口在前台时也提醒
```

## 已知限制

- **启动后会安静一段时间**（默认 30 秒）。Harness 启动时会恢复并重放所有历史会话，
  这些事件看起来和新活动一样，所以插件用宽限期避开误报。真实任务不会在 30 秒内完成。
- 仅在 **Windows** 上提供系统通知和声音（使用 WinRT 通知与 `winmm` 的 `PlaySoundW`）。
- 浏览器直接打开 `dsh web` 时没有 Host 进程，只有卡片。
- 诊断日志写在 `%APPDATA%\Harness Notify\notify.log`，记录每次提醒决策及其原因，可随时删除。

## 许可证

MIT
