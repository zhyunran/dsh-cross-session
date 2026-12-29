# How we checked dsh-cross-session

[English home](../../README.en.md) · [中文](checks.md) · `dsh-cross-session@0.3.0-rc.1`

These Windows runs used isolated DSH Web profiles, synthetic data and a local offline model adapter. They exercise the actual host and plugin.

Two independent sessions sent and received a 46-byte file, waited for a reply and searched and read it back. Received bytes matched the input. Reading across working directories and creating a peer were denied by default.

| DSH Web | Result | Scope |
| --- | --- | --- |
| `0.2.0-rc.2` | Pass | File and reply |
| `0.2.2-rc.5` | Pass | File and reply |
| `0.3.0-rc.5` | Pass | File and reply |
| `0.4.0-rc.1` | Pass | File and reply |

## Scope

Each host used a new temporary home and one Web profile with the same five community plugins. We compared runtime files, exercised the example and checked removal. Day-to-day Desktop use, other operating systems and every model were outside this test. Other plugins and settings can change behavior.

## Repeat the check

1. Check `dsh --version`. In a clean environment, follow the [installation guide](../../README.en.md) and note the installed source and version.
2. Run the example with synthetic data. Compare your actual result. Stop if the host reports a version conflict.
3. In the repository root, `npm test` runs 55 tests with Node.js. These are separate from the host runs shown above and require no real chat.
4. Remove the plugin as described on the project page. Review any messages, files, overrides and other actions separately.

Keep private chats, attachments, IDs, paths, account details, credentials and raw logs out of public issues. Reproduce with synthetic data.
