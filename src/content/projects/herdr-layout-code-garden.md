---
id: herdr-layout-code-garden
name: herdr-layout--code-garden
slug: herdr-layout-code-garden
tagline: 'A cozy pixel garden for your coding agents, as a layout for Herdr.'
description:
  short: >-
    A pixel-art garden layout for Herdr that turns every coding agent into a
    potted plant whose mood matches its status.
  long: >-
    Code Garden is a layout for Herdr that turns every coding agent into a
    potted house plant with a face. Each plant sways while its agent works,
    droops and asks for water when it needs you, blooms when it's done, and
    dozes off when it's idle, and it grows from Seedling to Full grown as the
    agent's total working time adds up. There are 16 plants to choose from,
    picked from a badge in the pane header, with defaults such as a sunflower
    for Claude and a cactus for Codex. A watering can button jumps straight to
    agents that need you, a pixel sky follows the time of day, and 70 little
    garden scenes play under the title. Terminals, tabs, splits, keys, and the
    Files and Changes panels work as in Herdr's default layout. Plants are ASCII
    pixel maps, and scenes, sky and colors can also be edited. It was built and
    tested on Herdr 0.1.17, and nothing reaches the network.
banner:
  src: >-
    https://raw.githubusercontent.com/jparkerweb/herdr-layout--code-garden/main/preview.png
  alt: herdr-layout--code-garden banner
  source: repo
topics:
  - herdr-layout
  - coding-agents
  - herdr
  - pixel-art
  - equill-plugin
category: plugin
theme: agents
primaryLanguage: JavaScript
languages:
  - name: PowerShell
    percent: 1.98
  - name: Shell
    percent: 1.69
  - name: JavaScript
    percent: 93.66
  - name: Python
    percent: 2.67
stars: 9
links:
  repo: 'https://github.com/jparkerweb/herdr-layout--code-garden'
  homepage: 'https://herdr.dev/layouts/jparkerweb/herdr-layout--code-garden/'
featured: false
sortOrder: 991
status: active
lastCommit: '2026-11-25T19:39:32Z'
_source:
  repo: 'https://github.com/jparkerweb/herdr-layout--code-garden'
  sha: HEAD
  fetchedAt: '2026-12-21T21:24:25.825Z'
---
Code Garden is a layout for Herdr that turns every coding agent into a potted house plant with a face. Each plant sways while its agent works, droops and asks for water when it needs you, blooms when it's done, and dozes off when it's idle, and it grows from Seedling to Full grown as the agent's total working time adds up. There are 16 plants to choose from, picked from a badge in the pane header, with defaults such as a sunflower for Claude and a cactus for Codex. A watering can button jumps straight to agents that need you, a pixel sky follows the time of day, and 70 little garden scenes play under the title. Terminals, tabs, splits, keys, and the Files and Changes panels work as in Herdr's default layout. Plants are ASCII pixel maps, and scenes, sky and colors can also be edited. It was built and tested on Herdr 0.1.17, and nothing reaches the network.

## Install

### With your agent

Ask your coding agent: *"Add the Herdr layout from https://github.com/jparkerweb/herdr-layout--code-garden"*. Herdr's own instructions tell agents how to install a shared layout, and `RECIPE.md` explains everything this one does.

### With the install script

```sh
git clone https://github.com/jparkerweb/herdr-layout--code-garden
cd herdr-layout--code-garden
./install.sh          # macOS / Linux / Git Bash
.\install.ps1         # Windows PowerShell
```

The script copies the layout, theme and mods into `~/.config/herdr-app` (or `$HERDR_APP_HOME`). It runs `herdr-app check` on each mod and switches to the layout. It won't overwrite anything that already exists. To update an earlier Code Garden install, use `--update` (`-Update` in PowerShell). To install without switching, use `--no-switch` (`-NoSwitch`).

### By hand

Copy `layouts/`, `themes/` and `mods/` into `~/.config/herdr-app/`, then:

```sh
herdr-app do layout.switch --name code-garden
```

Your own layout stays as it was. `Ctrl+Shift+L` switches between layouts.
