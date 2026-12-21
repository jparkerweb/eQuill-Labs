---
id: highwater
name: highwater
slug: highwater
tagline: >-
  See how much of your Claude, OpenAI, Gemini and Devin allowance is left, and
  whether it will last until it renews.
description:
  short: >-
    Native desktop app and terminal command that shows how much of your Claude,
    OpenAI, Gemini and Devin allowance is left and whether it will last.
  long: >-
    Highwater is a native desktop app and a terminal command, written in Rust,
    that shows how much of your Claude, OpenAI, Gemini and Devin allowance is
    left and whether it will last until it renews. It reads the tools you're
    already signed in to, with no account, API key or telemetry, draws each
    allowance against even pace, and carries your pace forward to name the day
    you'd run out. It tracks the weekly or monthly allowance, the 5-hour
    session, a model's own cap and reset credits about to expire, and breaks
    token use down by project, model, effort and subagent, with an estimated
    cost at public API rates for Claude models. Small monitor windows stay on
    top, and themes are TOML files that reload while the app runs. The companion
    `tide` command gives the same numbers as text, JSON or a status line, can
    hold a long job until no limit or outage is in the way, and runs as a
    read-only MCP server over stdio so an agent can check before it starts. It
    is developed and tested on Windows 11; macOS and Linux compile from the same
    code but have not been run yet, and the Gemini reader has not been tried
    against a live account.
banner:
  src: 'https://github.com/jparkerweb/highwater/blob/main/banner.jpg?raw=true'
  alt: highwater banner
  source: repo
topics:
  - ai-budget
  - ai-usage
  - ai-usage-monitor
  - equill-utility
category: utility
theme: utilities
primaryLanguage: Rust
languages:
  - name: Rust
    percent: 99.64
  - name: Shell
    percent: 0.36
stars: 0
links:
  repo: 'https://github.com/jparkerweb/highwater'
  homepage: 'https://highwater.equilllabs.com/'
featured: true
sortOrder: 0
status: active
lastCommit: '2026-12-21T20:28:24Z'
_source:
  repo: 'https://github.com/jparkerweb/highwater'
  sha: HEAD
  fetchedAt: '2026-12-21T21:15:46.602Z'
---
Highwater is a native desktop app and a terminal command, written in Rust, that shows how much of your Claude, OpenAI, Gemini and Devin allowance is left and whether it will last until it renews. It reads the tools you're already signed in to, with no account, API key or telemetry, draws each allowance against even pace, and carries your pace forward to name the day you'd run out. It tracks the weekly or monthly allowance, the 5-hour session, a model's own cap and reset credits about to expire, and breaks token use down by project, model, effort and subagent, with an estimated cost at public API rates for Claude models. Small monitor windows stay on top, and themes are TOML files that reload while the app runs. The companion `tide` command gives the same numbers as text, JSON or a status line, can hold a long job until no limit or outage is in the way, and runs as a read-only MCP server over stdio so an agent can check before it starts. It is developed and tested on Windows 11; macOS and Linux compile from the same code but have not been run yet, and the Gemini reader has not been tried against a live account.

## Install

Download the file for your system from the [latest release](https://github.com/jparkerweb/highwater/releases/latest),
unpack it, and run `highwater`. There's no installer. Or build it:

```sh
cargo build --release
```

You need Rust 1.92 or newer and a C compiler (SQLite is compiled in). That makes two programs in
`target/release`. Keep them in the same folder:

| | |
|---|---|
| `highwater` | The app: window, tray icon, monitors, alerts |
| `tide` | The terminal companion |

Highwater finds your tools by itself. Extra accounts in folders such as `~/.claude-work` or
`~/.codex-personal` are picked up too, and you can add any other folder in Settings.

**Updating.** Once a day the app asks GitHub whether a newer version is out, and shows a button at the top
of the window that opens its page. It doesn't replace itself: quit Highwater from its tray menu, then put the
new `highwater` and `tide` over the old ones. Settings and history are kept in another folder, so they stay.
