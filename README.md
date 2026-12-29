# 跨会话传文件，等对方回话

[English](README.en.md) · [zhyunran](https://github.com/zhyunran) / `dsh-cross-session` · 源码版 `0.3.0-rc.1` · [MIT](LICENSE) · [安装](#安装与移除) · [反馈](#记录与反馈) · [按用途选插件](docs/zhyunran/catalog.md)

海报写着 **19:00 开场**。把场次表交给另一个窗口核对，能不能在原窗口直接找到它的回答？

| 海报设计 | 场次校对 |
| --- | --- |
| 发出 `场次表.txt`，问开场时间 | 收到附件，读到两行时间 |
| 等待回复，再搜 `19:30` | “19:00 是入场，19:30 才开场。” |

`dsh-cross-session` 让两个独立的 DSH 顶层会话互发消息和附件。对方保留自己的历史和模型。你可以回到发送窗口，搜索、读取对方实际写下的回答。

[拿场次表试一次](docs/zhyunran/showtime.txt) · [六个工具与权限](docs/zhyunran/reference.md) · [查看版本变化](CHANGELOG.md)

> **使用前**　默认只连接同一配置中**工作目录相同**的顶层会话，关闭新建会话功能。请先确认双方可信。对方能读消息和附件，发送可能唤醒模型、调用工具并产生费用。目录匹配无法限制模型本身的权限。

## 试一次

1. 安装后，在同一个临时工作目录开两个普通会话，分别取名“海报设计”和“场次校对”。先在校对窗口说一句“只核对场次，不改文件”，以便它出现在列表里。
2. 把[场次表](docs/zhyunran/showtime.txt)保存在该目录，文件名用 `场次表.txt`。把下面这段发给“海报设计”。

> 先列出会话，确认只有一个“场次校对”。把场次表.txt 发给它，问“海报写着 19:00 开场，和附件一致吗？”等对方回答，搜索它的对话记录，把包含 19:30 的那句原话给我。找不到就说没找到。

**核对结果**　到校对窗口确认原文。**送达、开始处理、给出答案是三件事。** 若对方改用了别的表述，可以直接读最后一条回答。

![校对窗口收到场次表并给出回复](docs/zhyunran/receipt.png)

上图来自使用相同附件提示的独立测试会话。文件、消息和检索都经过 DSH，核对时间的回答由离线测试程序生成。部分客户端会把附件块显示为“未知内容块”。消息头单列了文件名和大小，本次另行核对了全部 46 个字节。

## 安装与移除

在 Windows 的独立 DSH Web 环境实测了 `0.2.0-rc.2` · `0.2.2-rc.5` · `0.3.0-rc.5` · `0.4.0-rc.1`。其他版本请先核对兼容性。

**同名提醒**　npm 上单独的包名 `dsh-cross-session` 指向不同仓库。请确认来源为 `github:zhyunran/dsh-cross-session`，不要省略作者。

在单独准备的测试环境中，先运行 `dsh --version`。检查[源码](lib/)和[默认配置](cordis.patch.yml)后，再执行下方命令。选择 `web` 本身不会隔离个人资料。

```sh
dsh plugin --profile web add github:zhyunran/dsh-cross-session
```

如果使用桌面版，请先核对它自带的 CLI 和 `desktop` 配置。本文的运行测试覆盖 Web。宿主拒绝安装时不要跳过版本检查。

[旧发行版 v0.2.1](https://github.com/zhyunran/dsh-cross-session/releases/tag/v0.2.1) · 旧版允许跨目录互读并默认开启新建会话。升级前检查自定义配置，已有覆盖项可能继续生效。

要移除，先保存工作，执行下方命令。如果宿主没有自动更新，请重新加载相应配置。移除插件不会撤回已发生的操作或清除数据。

```sh
dsh plugin --profile web remove dsh-cross-session
```

## 记录与反馈

[反馈一次试用](https://github.com/zhyunran/dsh-cross-session/issues/new?template=tryout.yml) · [工具与设置](docs/zhyunran/reference.md) · [复测记录](docs/zhyunran/checks.md) · [版本变化](CHANGELOG.md)

如果有一步不顺，请写上 DSH 版本、插件版本和卡住的那一步。不要附上真实对话、文件、会话 ID、绝对路径、账号、密钥或完整日志。请用虚构资料重现。

如果只想让直接委派的子代理汇报进度，选 [父子消息](https://github.com/zhyunran/dsh-subagent-parent-message)。

[试一试场次表，告诉我你在哪一步卡住了](https://github.com/zhyunran/dsh-cross-session/issues/1)
