---
id: plan2code
name: plan2code
slug: plan2code
tagline: 'Release License Platforms: Windows, macOS, Linux'
description:
  short: >-
    A spec-driven workflow for AI coding agents, with a browser dashboard where
    every step is a card and a desktop app.
  long: >-
    Plan2Code is a spec-driven workflow for AI coding agents that you work
    through on a page in your browser. The dashboard lists every step as a card,
    and each step's questions, progress and sign-offs arrive on that same page
    while the agent does the work. An approved plan becomes phase documents, and
    the agent builds to them one phase at a time; the specs are plain files in
    your repo, so the next session, agent and engineer start from the same plan.
    The steps run from an optional Pathfinder through Plan, Document, Implement
    and Finalize, alongside cards such as Quick task, Review, Handoff, Codebase
    X-ray, Diagnose a bug, PR Prep, Write missing tests, Clear out dead code,
    Update dependencies, Prototype a screen, Changelog and Git. The page also
    has an Ask tab for quick questions, a private Notebook, a session meter that
    suggests a fresh session as one grows long, and forty-eight built-in themes,
    with a Themes card for making your own. A desktop app for Windows, macOS and
    Linux puts the dashboard and the agent's terminal side by side, and the Loop
    builds every remaining phase of a spec with one fresh agent per phase. The
    `plan2code` command opens the dashboard directly in Claude Code, Devin and
    Codex, with starter templates for GitHub Copilot CLI, OpenCode, Gemini CLI,
    Pi and Cursor CLI, and any other agent CLI can be added as a custom agent.
    Version 3.4.4 is Apache 2.0 licensed.
banner:
  src: 'https://raw.githubusercontent.com/jparkerweb/plan2code/main/docs/banner.jpg'
  alt: plan2code banner
  source: repo
topics:
  - ai-developer-tools
  - ai-engineering
  - ai-sdlc
  - ai-sdlc-framework
  - spec-driven-development
category: app
theme: utilities
primaryLanguage: JavaScript
languages:
  - name: JavaScript
    percent: 87.82
  - name: TypeScript
    percent: 1.26
  - name: CSS
    percent: 1.85
  - name: HTML
    percent: 2.05
  - name: Rust
    percent: 7.02
  - name: Go
    percent: 0
stars: 1
links:
  repo: 'https://github.com/jparkerweb/plan2code'
  homepage: 'https://plan2code.jparkerweb.com/'
featured: true
sortOrder: 1
status: active
lastCommit: '2026-12-21T21:23:36Z'
_source:
  repo: 'https://github.com/jparkerweb/plan2code'
  sha: HEAD
  fetchedAt: '2026-12-21T21:24:25.825Z'
---
Plan2Code is a spec-driven workflow for AI coding agents that you work through on a page in your browser. The dashboard lists every step as a card, and each step's questions, progress and sign-offs arrive on that same page while the agent does the work. An approved plan becomes phase documents, and the agent builds to them one phase at a time; the specs are plain files in your repo, so the next session, agent and engineer start from the same plan. The steps run from an optional Pathfinder through Plan, Document, Implement and Finalize, alongside cards such as Quick task, Review, Handoff, Codebase X-ray, Diagnose a bug, PR Prep, Write missing tests, Clear out dead code, Update dependencies, Prototype a screen, Changelog and Git. The page also has an Ask tab for quick questions, a private Notebook, a session meter that suggests a fresh session as one grows long, and forty-eight built-in themes, with a Themes card for making your own. A desktop app for Windows, macOS and Linux puts the dashboard and the agent's terminal side by side, and the Loop builds every remaining phase of a spec with one fresh agent per phase. The `plan2code` command opens the dashboard directly in Claude Code, Devin and Codex, with starter templates for GitHub Copilot CLI, OpenCode, Gemini CLI, Pi and Cursor CLI, and any other agent CLI can be added as a custom agent. Version 3.4.4 is Apache 2.0 licensed.

## Install and start

### Before you start

- **Node.js 18 or newer** (22 or newer if you install Claude Code with npm). Check with `node --version`. No Node? Get it from [nodejs.org](https://nodejs.org/) (the LTS download), or run `winget install OpenJS.NodeJS.LTS` on Windows, `brew install node` on macOS, or use `nvm` on Linux. Then open a new terminal.
- **Git.** Check with `git --version`. The installer is fetched from GitHub with Git, and without it npm stops with `spawn git ENOENT`. No Git? Get it from [git-scm.com](https://git-scm.com/downloads), or run `winget install Git.Git` on Windows, `brew install git` on macOS, or use your package manager on Linux. Then open a new terminal.
- **Start from your project.** Open your terminal in the project you want to work on (`cd` into it) before you run anything. Plan2Code works on the folder you start it in.
- **Ways in.** `plan2code` (Claude Code, Devin or Codex), or type `/plan2code` in your agent (`$plan2code` in Codex).
- **No agent yet?** Install Claude Code, Codex or Devin first, or let the `plan2code` command's setup page walk you through it.

Installation needs network access and runs through the [skills CLI](https://skills.sh). The command installs the newest release: `#release` is a branch that moves to each release as it is published, so you never get unfinished work from `main`. To update, run `plan2code update`: it installs the newest release too, prints `Updating <old> -> <new>` (or `Already on <new>` and stops; `plan2code update --force` reinstalls anyway), and `plan2code update --main` takes the newest work on `main` instead. **Go back to a release** with `plan2code update --tag v3.0.2` (any release tag works). To remove everything, run `plan2code uninstall`: it asks first, then asks whether your own data in `~/.plan2code/` (notebooks, handoffs, settings) goes too. `--yes` skips the questions and keeps your data; add `--purge` to delete it.

```bash
npx --allow-git=all git+https://github.com/jparkerweb/plan2code.git#release
```

This fetches the installer to a temp directory, builds the workflow as Agent Skills, delegates
installation to `skills add`, and cleans up after itself. The installed skills work independently
from then on.

**Back at your prompt with no output at all?** The installer always opens the menu below, so nothing
means npm could not reach the repository and hid the reason. Run
`git ls-remote https://github.com/jparkerweb/plan2code.git` to see it: usually the network, a proxy
or the VPN.

The installer opens this menu (cloning and running `node install.js`, below, opens the same one):

```
╔═════════════════════════════════════════════════════════╗
║ INSTALL PLAN2CODE                                       ║
╠═════════════════════════════════════════════════════════╣
║  I.  INSTALL    Install skills + the plan2code command  ║
║  U.  UNINSTALL  Remove everything Plan2Code installed   ║
║  A.  ADVANCED   Project install, dev tools, and more    ║
║  Q.  QUIT       Exit                                    ║
╚═════════════════════════════════════════════════════════╝
```

### Start

1. `cd` into your project, then run `plan2code`. It starts Claude Code, Devin or Codex on the dashboard,
   and the dashboard opens in your browser.
2. In a project without an `AGENTS.md`, pick **Set up this project** first: Plan and Quick task
   need it.
3. Pick a card.

Already inside your agent? Type `/plan2code` instead (`$plan2code` in Codex).

Run `plan2code` from any project to open the dashboard in Claude Code, Devin or Codex (it asks which when more than one is installed). Flags, permission prompts, the desktop shortcut, other agent CLIs and the setup page for a missing agent are in [.readme/launcher.md](https://github.com/jparkerweb/plan2code/blob/main/.readme/launcher.md).

### The desktop app

<img src="https://raw.githubusercontent.com/jparkerweb/plan2code/main/docs/screenshots/app-terminal-dark.webp" alt="The desktop app: the Plan2Code dashboard on the left and the agent's terminal docked on the right.">

The installer also offers the **Plan2Code desktop app**: one window with the dashboard and your agent's terminal side by side, docked right or bottom. A launch card asks which agent, model and effort to start on, and once it is installed `plan2code` opens the app (`plan2code --classic` keeps the terminal flow). `plan2code update` updates the skills, the command and the app together.

The app is not code-signed (signing is not planned for now), so your system may ask you to allow it once. More about the app, a manual download and the Implementation Loop: [docs/desktop-app.md](https://github.com/jparkerweb/plan2code/blob/main/docs/desktop-app.md).

**Supported tools** (the agents the skills CLI can install into): every agent it supports, including Claude Code · Cursor ·
GitHub Copilot · Windsurf · Codex · Continue · Codeium · Zed · Amp · OpenCode · Devin · Crush · Pi ·
Gemini CLI · Cline · Roo · Kilo · Goose · Trae · Qwen Code.

**Launched by `plan2code`:** the `plan2code` command and the desktop app open the dashboard directly in Claude Code, Devin and Codex (the built-ins in `src/launcher/agents.json`). GitHub Copilot CLI, OpenCode, Gemini CLI, Pi and Cursor CLI come as starter templates, and you can add any other agent CLI as a custom agent in User Preferences → Agents & models.

The installer keeps one canonical copy of each skill under `~/.agents/skills/` and links it into
agents that maintain their own directory. To update, run `plan2code update` (or re-run the install command); to remove it all, run `plan2code uninstall`.

Use the installer rather than calling `skills add` against the repository root: recursive discovery
would also find maintainer-only skills under `.claude/skills/`. The installer targets `skills/`
explicitly.

<details>
<summary>Prefer to clone?</summary>

```bash
git clone https://github.com/jparkerweb/plan2code.git
cd plan2code
node install.js

# Only if you plan to modify or contribute to Plan2Code itself
npm install && npm run setup:hooks
```
</details>

---
