# Pick a DSH plugin by task

[中文](catalog.md) · Community projects by [zhyunran](https://github.com/zhyunran) · [Index file](../../market-index.json)

If two independent chats need to share a file, start with the first row. If a subagent just needs to tell its parent how far it got, use the fourth.

| Goal | Search term | Guide · pinned source | Before you try |
| --- | --- | --- | --- |
| Pass an attachment to a separate session and wait for its reply | `send files between sessions` | [dsh-cross-session](https://github.com/zhyunran/dsh-cross-session/blob/main/README.en.md) · [0.3.0-rc.1](https://github.com/zhyunran/dsh-cross-session/tree/8060ae5adccc590fb917bc8aaffd69525aa53279) | Same working directory by default. The recipient can run tools and call a model. |
| Save a chat with its attachments and presented files | `session export` | [dsh-session-bundle](https://github.com/zhyunran/dsh-session-bundle/blob/main/README.en.md) · [0.2.0](https://github.com/zhyunran/dsh-session-bundle/tree/630861711c207aa6c28e731e9fbcaaa5c707041d) | Review files, messages and paths before sharing the ZIP. |
| Start a conversation without tools | `tool-free chat` | [dsh-talk-mode](https://github.com/zhyunran/dsh-talk-mode/blob/main/README.en.md) · [0.2.4](https://github.com/zhyunran/dsh-talk-mode/tree/50733c7620f105f5b69fb344f3d2ba7e58c83ece) | Your input still goes to the selected model. |
| Report progress to a direct parent session | `parent child messaging` | [dsh-subagent-parent-message](https://github.com/zhyunran/dsh-subagent-parent-message/blob/main/README.en.md) · [0.1.5](https://github.com/zhyunran/dsh-subagent-parent-message/tree/1d6e0d0483879114f898b15a81e54dee6569b823) | Text only. Delivery can wake the parent. |
| Check the evidence for a long task | `task checklist` | [dsh-plan](https://github.com/zhyunran/dsh-plan/blob/main/README.en.md) · [0.7.1](https://github.com/zhyunran/dsh-plan/tree/f32f1a9b699210a9c77fe25d6d83a161d8cfef93) | 7–12 items. Continuing can consume model tokens. |

## Find these plugins in DSH

If your version offers **Custom plugin indexes**, turn it on under **Plugins → Experimental plugins**. Go to **Discover → Add index source** and paste the URL below. Only add sources you trust.

```text
https://raw.githubusercontent.com/zhyunran/dsh-cross-session/main/market-index.json
```

Search for `zhyunran` to list all five. Use a short phrase from the table to narrow it down. Full sentences can miss a match. In Creator mode with the read-only `plugin_market` tool available, try this request.

> Check the configured indexes for a way to send a file to a separate conversation. Search for “send files between sessions”. Check the repository owner, version, access and compatibility. Show me the source and what may run before installing anything.

Adding the index lets you browse it. Installation is a separate action. Each entry pins a GitHub commit. The index URL follows this project's main branch, so check the selected version when revisiting. A plugin can run code on your machine.

If Discover is missing, open the individual guide above for the GitHub install path. Check the full repository name, especially `zhyunran/dsh-cross-session`. The same name on npm points to another project. Third-party search tools and stores use their own catalogs.

## How this was checked

On Windows, the DSH Web `plugin_market` tool returned all five projects for `zhyunran` using this index in isolation. Each search term in the table returned its intended project first within these five entries. Tested on `0.2.2-rc.5`, `0.3.0-rc.5` and `0.4.0-rc.1`. The five Git targets were also installed together, exercised with test data and removed from clean Web profiles on those builds and `0.2.0-rc.2`. These checks cover the CLI and tool responses. Rankings in other indexes and the Desktop interface can differ.

[DSH index guide](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.md) · [Try the two-session example](https://github.com/zhyunran/dsh-cross-session/issues/1) · [Back to the guide](../../README.en.md)
