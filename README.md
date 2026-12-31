# Stelllink for Claude

Keep the files you make with Claude in Stelllink Drive. Save a report, table or attachment, get one link for it, and continue from that link in another conversation. Every revision keeps the same link, and you can go back to an earlier version.

## What you can ask

- "Save this report to Stelllink."
- "Open this Stelllink link and continue from there."
- "Save my changes as a new version and keep the old one."
- "Show the earlier versions and restore yesterday's."
- "Put these files in a folder called Q1 Plan."

## Use it in your language

Ask in the language you use. Stelllink is 스텔링크 in Korean.

- 日本語: 「このレポートのStelllinkへのファイル保存をお願い」
- 日本語: 「このStelllinkのファイルの続きを作業して」
- 한국어: "이 보고서 스텔링크에 파일 저장해 줘"
- 한국어: "스텔링크 파일 이전 버전으로 되돌려 줘"

## Skills

| Skill | What it does |
| --- | --- |
| `save-files` | Saves text from the conversation and files you attach |
| `continue-file` | Reopens a file and saves your changes as a new version |
| `version-history` | Shows the versions of a file and restores an earlier one |
| `organize-files` | Finds, renames and moves files, and makes folders |

## Before you start

You need a Stelllink account. Claude opens the Stelllink sign-in page when you connect, and you choose what to allow. The number of spaces, storage and file size depend on your Stelllink plan.

## What it connects to

The plugin contains instructions and one remote connection, `https://mcp.stelllink.com/mcp/v1`, run by PagesX. It has no hooks and runs no code of its own. When you ask Claude to save or change a file, the file's contents, name and location are sent to Stelllink. To save a file from your computer, attach it to the conversation or pick it in the upload card. The plugin doesn't run shell commands to send or download files.

The plugin works with files in Stelllink Drive. It doesn't read Google Drive, delete files or make them public.

[Help](https://help.stelllink.com/) · [Privacy](https://www.stelllink.com/privacy) · [Terms](https://www.stelllink.com/terms) · team@pagesx.com

The license in this repository covers the plugin's files, not the Stelllink service or its name and logo.
