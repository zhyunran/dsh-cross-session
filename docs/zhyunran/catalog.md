# 在 DSH 里，哪个插件能帮上忙？

[English](catalog.en.md) · [zhyunran](https://github.com/zhyunran) 维护的五个社区项目 · [目录文件](../../market-index.json)

两个分别打开的窗口要传文件，看第一行。主会话派出的子任务只需要汇报进度，看第四行。

| 我想做什么 | 可以搜 | 使用说明 · 固定版本源码 | 用之前留意 |
| --- | --- | --- | --- |
| 两个独立窗口传附件、等回复 | `跨会话传文件` | [dsh-cross-session](https://github.com/zhyunran/dsh-cross-session#readme) · [0.3.0-rc.1](https://github.com/zhyunran/dsh-cross-session/tree/8060ae5adccc590fb917bc8aaffd69525aa53279) | 默认同一工作目录。收件方可能调用模型和工具。 |
| 保存对话、附件和展示的文件 | `导出会话 ZIP` | [dsh-session-bundle](https://github.com/zhyunran/dsh-session-bundle#readme) · [0.2.0](https://github.com/zhyunran/dsh-session-bundle/tree/630861711c207aa6c28e731e9fbcaaa5c707041d) | 分享 ZIP 前检查文件、对话和路径。 |
| 开一个不带工具的会话 | `纯聊天` | [dsh-talk-mode](https://github.com/zhyunran/dsh-talk-mode#readme) · [0.2.4](https://github.com/zhyunran/dsh-talk-mode/tree/50733c7620f105f5b69fb344f3d2ba7e58c83ece) | 输入仍会发给所选模型。 |
| 让子任务给直接父会话发进度 | `子代理汇报` | [dsh-subagent-parent-message](https://github.com/zhyunran/dsh-subagent-parent-message#readme) · [0.1.5](https://github.com/zhyunran/dsh-subagent-parent-message/tree/1d6e0d0483879114f898b15a81e54dee6569b823) | 只发文字，可能唤醒父会话。 |
| 查看一个长任务凭什么算完成 | `任务验收清单` | [dsh-plan](https://github.com/zhyunran/dsh-plan#readme) · [0.7.1](https://github.com/zhyunran/dsh-plan/tree/f32f1a9b699210a9c77fe25d6d83a161d8cfef93) | 7–12 项，继续执行会消耗额度。 |

## 让 DSH 和 AI 查到这五个插件

如果你的 DSH 有「插件 → 实验性插件 → 自定义插件市场」（Custom plugin indexes），开启后进入「发现 → 添加索引源」。确认信任来源后，粘贴下面的网址。

```text
https://raw.githubusercontent.com/zhyunran/dsh-cross-session/main/market-index.json
```

搜 `zhyunran` 能看到五个项目。找某一个时，先用表里的短词。输入整句有时会搜不到。创作者模式里如果能用只读的 `plugin_market` 工具，可以这样问。

> 在我已添加的插件目录里找一个能把文件发给另一个独立会话的插件。用“跨会话传文件”搜，核对仓库作者、版本、权限和兼容性。先给我看源码地址和可能触发的操作，等我确认后再安装。

添加目录只供浏览，安装还需要另一步。每个插件都固定到具体的一次 GitHub 提交。目录网址跟随本项目主分支，日后回来请再核对所选版本。安装插件会在本机运行代码。

如果没有「发现」，点击上表的项目名，按对应说明从 GitHub 安装。记得核对完整仓库名，尤其是 `zhyunran/dsh-cross-session`。npm 上的同名包来自另一个项目。其他作者维护的市场和查找工具有各自的收录规则。

## 怎么测的

在 Windows 的独立 DSH Web 环境里，只加载这份目录，用 `plugin_market` 搜 `zhyunran` 能列出五个项目。逐一搜索表内短词，对应项目在这五项里均排第一。测过的目录版本为 `0.2.2-rc.5`、`0.3.0-rc.5`、`0.4.0-rc.1`。另在这三个版本和 `0.2.0-rc.2` 的空白 Web 配置中，把五个指定提交一起安装，用虚构数据检查后移除。测试覆盖命令行和工具返回结果。其他市场的排名和桌面界面可能不同。

[DSH 目录说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.md) · [试一试两个窗口核对场次表](https://github.com/zhyunran/dsh-cross-session/issues/1) · [返回跨会话项目](../../README.md)
