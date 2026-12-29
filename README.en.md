# Send a file to another DSH session

[中文](README.md) · [zhyunran](https://github.com/zhyunran) / `dsh-cross-session` · Source `0.3.0-rc.1` · [MIT](LICENSE) · [Install](#install-or-remove) · [Tests](#tests-and-feedback) · [Five plugins by task](docs/zhyunran/catalog.en.md)

The poster says **the show starts at 19:00**. A second chat can check it against the schedule. How do you get its exact answer back?

| Poster design | Schedule check |
| --- | --- |
| Send `场次表.txt` and ask about the start time | Read the two times in the attachment |
| Wait, then search for `19:30` | “Doors at 19:00. The show starts at 19:30.” |

`dsh-cross-session` connects two independent top-level DSH sessions. Each keeps its own history and model. Send a task with an attachment, then search or read the reply in the recipient's transcript.

[Try the schedule](docs/zhyunran/showtime.txt) · [Six tools and permissions](docs/zhyunran/reference.en.md) · [Changes](CHANGELOG.md)

> **Before use**　By default only top-level sessions with the **same working directory** in one profile can communicate. Session creation is off. Check that both sessions are trusted. Sending can start a model turn, tool calls and charges. A directory match does not restrict the model’s own permissions.

## Try it

1. After installation, open two top-level sessions in one temporary working directory. Name them **Poster** and **Schedule**. Send Schedule a short instruction first so it is no longer blank.
2. Save [the sample](docs/zhyunran/showtime.txt) as `场次表.txt` in that directory. In Poster, try this request.

> List the sessions first. If there is exactly one Schedule, send it 场次表.txt and ask whether the show starts at 19:00. Wait for the reply, search that session for 19:30 and quote the original sentence. Say if no match was found.

**Verify the result.** Check the original in Schedule. **Accepted, started and answered are distinct states.** If the reply uses different wording, read the latest answer.

![The receiving session, file name and reply](docs/zhyunran/receipt.png)

This DSH test session used the same attachment header. Real message, attachment and transcript tools handled the exchange. An offline test adapter generated the response. Some clients render a file block as “unknown content”. The header lists the name and size. All 46 bytes were checked separately.

## Install or remove

Tested on Windows with separate DSH Web environments running `0.2.0-rc.2` · `0.2.2-rc.5` · `0.3.0-rc.5` · `0.4.0-rc.1`. Check compatibility before trying another build.

**Name collision**　The unqualified npm name `dsh-cross-session` points to a different repository. Check the full `github:zhyunran/dsh-cross-session` source.

Start with `dsh --version` in a separate test environment. Review the [code](lib/) and [bundle defaults](cordis.patch.yml). The profile name `web` alone does not isolate personal data.

```sh
dsh plugin --profile web add github:zhyunran/dsh-cross-session
```

For Desktop, check the bundled CLI and its `desktop` profile. The tests below cover Web. Stop if DSH rejects the version.

[Earlier release v0.2.1](https://github.com/zhyunran/dsh-cross-session/releases/tag/v0.2.1) · The older build permits cross-directory access and creation by default. Review any profile overrides when upgrading.

To remove it, save your work and run the following command. Reload the profile if needed. Removal leaves previous actions and data in place.

```sh
dsh plugin --profile web remove dsh-cross-session
```

## Tests and feedback

[Share feedback](https://github.com/zhyunran/dsh-cross-session/issues/new?template=tryout.yml) · [Reference](docs/zhyunran/reference.en.md) · [Test results](docs/zhyunran/checks.en.md) · [Changes](CHANGELOG.md)

Please include the host and plugin versions and the step you reached. Keep private chats, attachments, IDs, paths, account details, credentials and raw logs out of public issues. Reproduce with synthetic data.

For an update from a delegated child, see [Parent Message](https://github.com/zhyunran/dsh-subagent-parent-message).

[Try the showtime example and share your result](https://github.com/zhyunran/dsh-cross-session/issues/1)
