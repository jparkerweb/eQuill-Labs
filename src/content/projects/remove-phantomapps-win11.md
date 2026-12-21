---
id: remove-phantomapps-win11
name: remove-phantomapps-win11
slug: remove-phantomapps-win11
tagline: >-
  A PowerShell script that finds and removes "phantom" apps from Settings > Apps
  > Installed apps on Windows 11.
description:
  short: >-
    PowerShell script that finds and removes "phantom" entries from the
    Installed apps list on Windows 11.
  long: >-
    Remove-PhantomApps is a PowerShell script that finds and removes "phantom"
    apps from Settings > Apps > Installed apps on Windows 11: entries that still
    show in the list even though the app itself is gone. It runs as a dry run by
    default and changes nothing unless you pass `-Remove`, which asks for
    confirmation first. It covers classic Win32/MSI installs and AppX/MSIX
    (Store) packages, and flags an entry only when the evidence on disk is gone,
    such as a missing uninstaller and install folder. Each Uninstall key is
    exported to a `.reg` file before it is deleted so it can be restored with a
    double-click, while AppX packages are not backed up. The script removes only
    the entry, never files on disk, and logs everything removed or failed. It
    needs PowerShell 5.1 or 7+, with administrator rights for a full cleanup.
banner:
  src: >-
    https://github.com/jparkerweb/remove-phantomapps-win11/blob/main/banner.jpg?raw=true
  alt: remove-phantomapps-win11 banner
  source: repo
topics:
  - cleanup
  - equill-utility
  - win11
category: utility
theme: utilities
primaryLanguage: PowerShell
languages:
  - name: PowerShell
    percent: 100
stars: 1
links:
  repo: 'https://github.com/jparkerweb/remove-phantomapps-win11'
featured: false
sortOrder: 999
status: active
lastCommit: '2026-11-27T21:41:59Z'
_source:
  repo: 'https://github.com/jparkerweb/remove-phantomapps-win11'
  sha: HEAD
  fetchedAt: '2026-12-21T21:07:32.083Z'
---
Remove-PhantomApps is a PowerShell script that finds and removes "phantom" apps from Settings > Apps > Installed apps on Windows 11: entries that still show in the list even though the app itself is gone. It runs as a dry run by default and changes nothing unless you pass `-Remove`, which asks for confirmation first. It covers classic Win32/MSI installs and AppX/MSIX (Store) packages, and flags an entry only when the evidence on disk is gone, such as a missing uninstaller and install folder. Each Uninstall key is exported to a `.reg` file before it is deleted so it can be restored with a double-click, while AppX packages are not backed up. The script removes only the entry, never files on disk, and logs everything removed or failed. It needs PowerShell 5.1 or 7+, with administrator rights for a full cleanup.
