# dsh-cross-session · 工具与设置

[返回项目首页](../../README.md) · [English](reference.en.md)

## 哪些会话能互相看见

安装到同一个 DSH 配置中的顶层会话，共用同一工作目录时，才会默认互相可见。不同目录、嵌套的子目录、缺少有效目录的会话都应先核实。空白会话默认不在列表中。会话标题重名时请用 ID。

| 要做什么 | 工具 | 验收依据 |
| --- | --- | --- |
| 找到对方 | `cross_session_list` | 确认标题、工作目录和 ID |
| 发送附件和问题 | `cross_session_send` | 检查逐个目标的投递结果 |
| 等对方处理 | `cross_session_wait` | 检查空闲状态和最后回复 |
| 找一句原话 | `cross_session_search` | 多个关键词必须出现在同一条消息里 |
| 看上下文 | `cross_session_read` | 核对消息内容和先后顺序 |
| 另开独立会话 | `cross_session_create` | 需要明确启用，默认关闭 |

`cross_session_create` 在允许创建时接受 `cwd`、`title`、`workspace_id` 和 `agent_preset` 等参数。有效的工作区可让会话在侧栏显示。没有匹配工作区时检查 `attached` 和 `workspaceWarning`。创建过程不会自动分配首个任务。

## 配置

以下为当前源码版附带的访问设置。先检查个人配置中是否有旧覆盖。仅在隔离环境试验，修改后重新加载对应配置。

```yaml
- id: dsh-cross-session
  config:
    access: workspace
    allowCreate: false
    maxCreatePerMinute: 5
```

- `access` 可以选 `workspace`、`allowlist` 或 `all`。`all` 会放宽跨目录访问。`allowlist` 和 `denylist` 接受会话 ID、完整标题或 `cwd:路径`。拒绝列表优先。
- `allowRead` 和 `allowSend` 默认开启。需要限制读取或发送时可分别关闭。允许创建时请显式核对 `createRoots`，空列表不限制创建目录。
- `includeHeader` 默认开启，`messageSource` 默认为 `agent-message`。保留来源标记可区分会话消息和人工输入。文件名是消息的一部分，发送前先检查。
- 单次默认上限为 8 个附件，每个 25 MiB。长记录可能截断。涉及历史、磁盘文件和工具权限时先检查 [完整选项](../../lib/config.js)。
- 目标会话可在窗口关闭时被唤醒。超时后先检查记录再决定是否重发，避免互相等待。接收方能否理解某种文件，取决于模型和宿主。
- 需要跨目录协作的老用户应先明确选定可信的会话，再考虑调整名单。配置限制只作用于本插件。

## 工具参考

### `cross_session_list`

```jsonc
{
  "query": "场次校对",      // 可选：标题 / id / cwd 子串
  "include_self": false,
  "include_subagents": false,
  "include_blanks": false,
  "limit": 20                 // 上限 50
}
```

返回 `{ total, matched, hidden, sessions[] }`，每行含 `id`、`title`、`cwd`、`updatedAt`、`running`、`live`、`blank`、`self`。

### `cross_session_send`

```jsonc
{
  "to": "场次校对",        // id 或唯一标题；字符串或字符串数组
  "message": "……",
  "files": ["场次表.txt"],  // 绝对路径，或相对本会话 cwd
  "mode": "followup",               // followup=下一回合 | steer=当前回合下一步
  "expect": "auto",                 // auto | reply | transcript
  "wait": false,                    // true=阻塞到对方空闲并返回最终文本
  "timeout_seconds": 120
}
```

- `to` 支持单个目标或数组（一次发给多个会话）。数组发送的是**同一条**消息；要给每个会话不同指令就分别调用。
- `files` 的字节会原样复制进 DSH 的持久附件库，在对方对话里以真正的 `file` 块出现——请在接收端核对实际内容，预览因客户端而异。
- `mode: "followup"` 排到下一回合并唤醒目标；`mode: "steer"` 若目标正在跑，则插入它下一步。
- `expect` 只控制写进消息里的指引：
  - `transcript`：在你自己会话里干完即可，发送方会读你的对话原文（最适合「读原文验收」）；
  - `reply`：完成后用 `cross_session_send` 把结果发回来；
  - `auto`：有用就回，发送方也可能直接读。
- 成功返回前会走 `ctx.sessions.flush` 落盘；**冷会话**会经 Session controller 用它自己的 preset/模型选择恢复成真实会话。
- 返回里有 `baselineSeq`；以后把它作为 `after_seq` 传给 `cross_session_read` 就能只看新增内容。

### `cross_session_read`

```jsonc
{
  "session": "session-…",
  "limit": 20,                    // 最近 N 条，上限 200
  "after_seq": 1234,              // 只取 seq >= 此值（增量轮询）
  "include_tools": false,         // 是否包含工具调用/结果
  "max_chars_per_message": 2000
}
```

通过 `Session.inspect` 读持久日志，活会话和冷会话都能读，且不会激活 Agent。条目形如 `{ seq, time, role, source?, tools?, text }`。

### `cross_session_search`

```jsonc
{
  "session": "session-…",
  "query": "19:30",     // 空格分词，所有词必须出现在同一条消息
  "limit": 10,
  "context_chars": 160,
  "include_tools": false,
  "case_sensitive": false,
  "after_seq": 0
}
```

返回带 `seq` / `time` / `role` 的片段；要看上下文就用 `cross_session_read({ after_seq: hit.seq - 50 })`。

### `cross_session_wait`

```jsonc
{
  "sessions": ["C", "D", "E"],
  "timeout_seconds": 120,   // 所有目标共享的总预算
  "after_seq": 1234         // 只报告 seq >= 此值的 assistant 消息
}
```

每个目标一行：`{ live, wasRunning, started, idle, timedOut, elapsedMs, lastAssistant?, error? }`。超时是**报告**而不是抛错，部分进度不会丢。

## 工作原理

```
 A 的 agent 回合
   │  cross_session_send
   ▼
 按 id/标题解析目标 ──► ctx.sessionController.resolveAgent(target)
   │                      ├─ 已活？直接用
   │                      └─ 冷？用它自己的 preset + 模型选择恢复
   ├─ 文件 → ctx.attachments.saveFile(bytes) → FileAttachmentRef
   ├─ createUserMessage(content, { kind:'agent-message', form:'relay', senderSessionId:A })
   ├─ agent.followup(message)（或 agent.steer）
   └─ ctx.sessions.flush(agent.session)   ← 持久化屏障
        │
        ▼
 B 自己的 agent loop：inbox → user/message → 模型回合 → assistant/message → turn/end
        │
        ▼
 A 之后：cross_session_read / _search / _wait → 读 B 的持久日志
```
