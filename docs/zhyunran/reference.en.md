# dsh-cross-session · Reference

[Project home](../../README.en.md) · [中文](reference.md)

## Which sessions can talk?

By default, top-level sessions must share a profile and working directory. A nested directory is a different directory. Blank sessions are hidden by default. Use IDs when titles are ambiguous.

| Task | Tool | What to check |
| --- | --- | --- |
| Locate a peer | `cross_session_list` | Title, directory and ID |
| Send a task and files | `cross_session_send` | Delivery result for each target |
| Wait for work | `cross_session_wait` | Idle state and latest answer |
| Find a quotation | `cross_session_search` | All query terms must occur in one message |
| Read context | `cross_session_read` | Message text and order |
| Create a peer | `cross_session_create` | Explicit opt-in, off by default |

When enabled, `cross_session_create` accepts options including `cwd`, `title`, `workspace_id` and `agent_preset`. Check `attached` and `workspaceWarning` if a new session is missing from the sidebar. Creation does not assign an initial task.

## Configuration

The source build ships these settings. Check for earlier overrides, test separately and reload the affected profile after changes.

```yaml
- id: dsh-cross-session
  config:
    access: workspace
    allowCreate: false
    maxCreatePerMinute: 5
```

- `access` accepts `workspace`, `allowlist` and `all`. The last permits cross-directory access. Allow and deny lists accept IDs, exact titles and `cwd:path` entries. The deny list takes precedence.
- `allowRead` and `allowSend` are enabled by default. For creation, check `createRoots` carefully. An empty list leaves directories unrestricted.
- The defaults for `includeHeader` and `messageSource` are `true` and `agent-message`. Keep attribution visible. File names become part of the message.
- Defaults allow eight attachments of up to 25 MiB each. Long transcripts may be truncated. Review the [complete settings](../../lib/config.js) before using private data.
- A peer may start working even with the window closed. After a timeout, inspect its log before retrying. Avoid circular waits. File interpretation depends on the host and model.
- If an older workflow needs cross-directory access, identify trusted peers before widening the policy. This policy only applies to this plugin.

## Tool reference

### `cross_session_list`

```jsonc
{
  "query": "Schedule",      // optional: title / id / cwd substring
  "include_self": false,
  "include_subagents": false,
  "include_blanks": false,
  "limit": 20                 // max 50
}
```

Returns `{ total, matched, hidden, sessions[] }` with `id`, `title`, `cwd`, `updatedAt`, `running`, `live`, `blank`, `self`.

### `cross_session_send`

```jsonc
{
  "to": "Schedule",       // id or unique title; string OR string[]
  "message": "…",
  "files": ["场次表.txt"],  // absolute or relative to this session's cwd
  "mode": "followup",              // followup (next turn) | steer (current step)
  "expect": "auto",                // auto | reply | transcript
  "wait": false,                   // true = block until peers idle, return final text
  "timeout_seconds": 120
}
```

- `to` accepts one target or an array for fan-out. Fan-out sends the **same** message; for per-session instructions, call once per session.
- `files` are copied byte-for-byte into DSH's durable attachment store and arrive as real `file` blocks in the target conversation — readable by the peer's model and visible to its user.
- `mode: "followup"` queues for the next turn and wakes the target. `mode: "steer"` interjects at the target's next step if it is already running.
- `expect` only controls the guidance written into the delivered message:
  - `transcript` — "finish in your own session; the sender will read your transcript" (best for acceptance-by-reading);
  - `reply` — "send the result back with `cross_session_send`";
  - `auto` — reply if useful; the sender may also read.
- Delivery is flushed through `ctx.sessions.flush` before success is reported, and a **cold** target is resumed through the Session controller with its own preset/model selection.
- The result includes `baselineSeq`; pass it as `after_seq` to `cross_session_read` later to see exactly what is new.

### `cross_session_read`

```jsonc
{
  "session": "session-…",
  "limit": 20,                    // most recent entries, max 200
  "after_seq": 1234,              // only entries at/after this seq (incremental polling)
  "include_tools": false,         // include tool calls/results
  "max_chars_per_message": 2000
}
```

Reads the durable log through `Session.inspect` for both live and cold sessions; no Agent is activated. Entries are `{ seq, time, role, source?, tools?, text }`.

### `cross_session_search`

```jsonc
{
  "session": "session-…",
  "query": "19:30",     // all whitespace-separated terms must appear in one message
  "limit": 10,
  "context_chars": 160,
  "include_tools": false,
  "case_sensitive": false,
  "after_seq": 0
}
```

Returns snippets with `seq`, `time`, `role`; follow up with `cross_session_read({ after_seq: hit.seq - 50 })` for context.

### `cross_session_wait`

```jsonc
{
  "sessions": ["C", "D", "E"],
  "timeout_seconds": 120,   // total budget shared across all targets
  "after_seq": 1234         // only report assistant messages at/after this seq
}
```

Returns one row per target: `{ live, wasRunning, started, idle, timedOut, elapsedMs, lastAssistant?, error? }`. Timeouts are reported, not thrown, so partial progress survives.

## How it works

```
 A (agent turn)
   │  cross_session_send
   ▼
 resolveSession by id/title ──► ctx.sessionController.resolveAgent(target)
   │                               ├─ live? use it
   │                               └─ cold? resume with its own preset + model
   ├─ files → ctx.attachments.saveFile(bytes) → FileAttachmentRef
   ├─ createUserMessage(content, { kind:'agent-message', form:'relay', senderSessionId:A })
   ├─ agent.followup(message)  (or agent.steer)
   └─ ctx.sessions.flush(agent.session)   ← durability barrier
        │
        ▼
 B's own agent loop: inbox → user/message → model turn → assistant/message → turn/end
        │
        ▼
 A later: cross_session_read / _search / _wait  → reads B's durable log
```
