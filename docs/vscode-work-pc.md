---
sidebar_position: 7.5
---

# VS Code: work PC snapshot

An exact copy of the VS Code setup on my **work PC**, taken on **2026-12-02**, so another machine (my home PC, `MATARINDO`) can be made to match it. The [VS Code](./vscode.md) page is the general recipe; this page is what is actually installed and configured on the work PC today.

| | |
| --- | --- |
| VS Code | **1.149.0** (x64, user install) |
| Extensions | **15**, none disabled |
| Profiles | Default only (plus the built-in **Agents** profile VS Code creates on its own) |
| `keybindings.json` | None. Default shortcuts |
| User snippets | None |
| Settings Sync | **On** (signed in) |

:::info Nothing was removed
The work PC's `settings.json` has no tokens, keys, passwords, emails or machine-specific paths, so it is published below unchanged. The raw files are also in this repo: [`static/vscode/work-pc/`](https://github.com/JouberthAlves/DevSetup---Using-Docusaurus/tree/master/static/vscode/work-pc).
:::

## Differences from the VS Code page

If the home PC already follows [VS Code](./vscode.md), these are the only things that change:

| What | VS Code page | Work PC |
| --- | --- | --- |
| Prettier quotes | `singleQuote: false` | `singleQuote: true`, `jsxSingleQuote: true` |
| Extra settings | | `workbench.reduceMotion`, `workbench.browser.openLocalhostLinks`, `explorer.confirmDragAndDrop`, `security.workspace.trust.untrustedFiles`, Claude Code panel location, Copilot completions off, chat sessions view off |
| Extensions added | | Regex Previewer, Rainbow CSV, Min Theme, Container Tools, Dev Containers, Live Preview, Code Spell Checker (+ pt-BR), JSON |
| Extensions missing | Fluent Icons (`miguelsolorio.fluent-icons`) | Not installed, so `workbench.productIconTheme` falls back to the default icons |

## 1. Install VS Code

```powershell
winget install --id Microsoft.VisualStudioCode -e
```

Open a **new** terminal and check that `code` works:

```bash
code --version
```

The work PC is on **1.149.0**. Any newer version is fine; VS Code updates itself.

## 2. Install the extensions

All 15, with the versions installed on the work PC:

| Extension | Id | Version |
| --- | --- | --- |
| Claude Code | `anthropic.claude-code` | 2.1.334 |
| Regex Previewer | `chrmarti.regex` | 0.6.0 |
| Prettier | `esbenp.prettier-vscode` | 12.4.0 |
| Rainbow CSV | `mechatroner.rainbow-csv` | 3.24.1 |
| Min Theme | `miguelsolorio.min-theme` | 1.5.0 |
| Symbols (file icons) | `miguelsolorio.symbols` | 0.0.26 |
| Container Tools | `ms-azuretools.vscode-containers` | 2.5.3 |
| Dev Containers | `ms-vscode-remote.remote-containers` | 0.481.0 |
| Live Preview | `ms-vscode.live-server` | 0.4.20 |
| Prisma | `prisma.prisma` | 31.13.0 |
| Live Server | `ritwickdey.liveserver` | 5.7.10 |
| Code Spell Checker | `streetsidesoftware.code-spell-checker` | 4.10.0 |
| Code Spell Checker (Brazilian Portuguese) | `streetsidesoftware.code-spell-checker-portuguese-brazilian` | 3.0.2 |
| JSON | `zainchen.json` | 2.0.2 |
| One Dark Pro | `zhuangtongfa.material-theme` | 3.20.7 |

**PowerShell** (Windows Terminal):

```powershell
$ext = @(
  "anthropic.claude-code",
  "chrmarti.regex",
  "esbenp.prettier-vscode",
  "mechatroner.rainbow-csv",
  "miguelsolorio.min-theme",
  "miguelsolorio.symbols",
  "ms-azuretools.vscode-containers",
  "ms-vscode-remote.remote-containers",
  "ms-vscode.live-server",
  "prisma.prisma",
  "ritwickdey.liveserver",
  "streetsidesoftware.code-spell-checker",
  "streetsidesoftware.code-spell-checker-portuguese-brazilian",
  "zainchen.json",
  "zhuangtongfa.material-theme"
)
foreach ($e in $ext) { code --install-extension $e --force }
```

**Bash** (Git Bash):

```bash
for e in \
  anthropic.claude-code \
  chrmarti.regex \
  esbenp.prettier-vscode \
  mechatroner.rainbow-csv \
  miguelsolorio.min-theme \
  miguelsolorio.symbols \
  ms-azuretools.vscode-containers \
  ms-vscode-remote.remote-containers \
  ms-vscode.live-server \
  prisma.prisma \
  ritwickdey.liveserver \
  streetsidesoftware.code-spell-checker \
  streetsidesoftware.code-spell-checker-portuguese-brazilian \
  zainchen.json \
  zhuangtongfa.material-theme
do code --install-extension "$e" --force; done
```

Or straight from the list in this repo (Git Bash):

```bash
curl -fsSL https://raw.githubusercontent.com/JouberthAlves/DevSetup---Using-Docusaurus/master/static/vscode/work-pc/extensions.txt \
  | tr -d '\r' | xargs -I{} code --install-extension {} --force
```

To pin the exact version, use `id@version`, for example `code --install-extension esbenp.prettier-vscode@12.4.0`. Without it you get the latest, which is usually what you want.

:::tip Optional: Fluent Icons
`settings.json` asks for the `fluent-icons` product icon theme, but the extension is **not** installed on the work PC, so it shows the default icons. To match the work PC exactly, skip it. To get the icons the setting asks for, also run `code --install-extension miguelsolorio.fluent-icons`.
:::

Check the result. It should print the same 15 ids:

```bash
code --list-extensions --show-versions
```

## 3. Paste the settings

Open **Ctrl + Shift + P → Preferences: Open User Settings (JSON)** and replace everything with the file below. Path on disk:

```
%APPDATA%\Code\User\settings.json
```

Or download it in one line (Git Bash). This **overwrites** the current file, so back it up first if it has anything you want to keep:

```bash
cp "$APPDATA/Code/User/settings.json" "$APPDATA/Code/User/settings.backup.json" 2>/dev/null
curl -fsSL -o "$APPDATA/Code/User/settings.json" \
  https://raw.githubusercontent.com/JouberthAlves/DevSetup---Using-Docusaurus/master/static/vscode/work-pc/settings.json
```

Full file, as it is on the work PC (comments are in Portuguese, VS Code accepts comments and trailing commas in this file):

```json
{
  /* --- ESTÉTICA E UI --- */
  "workbench.colorTheme": "One Dark Pro Night Flat",
  "window.autoDetectColorScheme": false,
  "workbench.preferredDarkColorTheme": "One Dark Pro Night Flat",
  "oneDarkPro.editorTheme": "One Dark Pro Night Flat",

  "workbench.colorCustomizations": {
    "[One Dark Pro Night Flat]": {
      "editorCursor.foreground": "#ffffffb5",
    },
  },

  "workbench.iconTheme": "symbols",
  "workbench.productIconTheme": "fluent-icons",
  "editor.fontFamily": "JetBrains Mono, Fira Code, monospace",
  "editor.fontLigatures": true,
  "editor.fontSize": 14,
  "editor.lineHeight": 1.8,
  "editor.minimap.enabled": false,
  "editor.renderLineHighlight": "gutter",
  "editor.renderWhitespace": "all",
  "workbench.startupEditor": "none",
  "workbench.activityBar.location": "top",
  "workbench.panel.showLabels": false,
  "workbench.reduceMotion": "off",
  "explorer.compactFolders": false,

  /* --- AUTO COMPLETE E LINGUAGENS --- */
  "editor.suggestSelection": "first",
  "vsintellicode.modifyConfigOnFocus": false,
  "javascript.suggest.autoImports": true,
  "typescript.updateImportsOnFileMove.enabled": "always",
  "javascript.updateImportsOnFileMove.enabled": "always",
  "editor.acceptSuggestionOnEnter": "on",
  "editor.quickSuggestions": {
    "other": true,
    "comments": false,
    "strings": true,
  },

  /* --- FORMATAÇÃO (PRETTIER) --- */
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "prettier.singleQuote": true,
  "prettier.jsxSingleQuote": true,
  "prettier.semi": false,
  "prettier.tabWidth": 2,
  "editor.tabSize": 2,

  /* --- ORGANIZAÇÃO DO EXPLORER --- */
  "explorer.fileNesting.enabled": true,
  "explorer.fileNesting.patterns": {
    "package.json": ".eslint*, prettier*, tsconfig*, vite*, pnpm-, bun.lockb, nest, package-lock*",
    "tailwind.config.": "tailwind.config, postcss.config*",
    ".env": ".env*",
  },
  "explorer.sortOrder": "foldersNestsFiles",
  "explorer.confirmDelete": false,

  /* --- TERMINAL E ARQUIVOS --- */
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "files.autoSave": "afterDelay",
  "files.associations": {
    "*.css": "css",
    ".env*": "dotenv",
  },
  "editor.wordWrap": "bounded",
  "editor.wordWrapColumn": 90,
  "liveServer.settings.CustomBrowser": "chrome",
  "workbench.browser.openLocalhostLinks": false,

  /* --- GIT --- */
  "git.autofetch": true,
  "git.confirmSync": false,
  "git.enableSmartCommit": true,
  "git.ignoreRebaseWarning": true,

  /* --- EXTENSÕES --- */
  "powermode.enabled": true,
  "github.copilot.nextEditSuggestions.enabled": true,
  "github.copilot.enable": {
    "*": false,
    "plaintext": false,
    "markdown": false,
    "scminput": false,
    "javascript": false,
  },
  "claudeCode.preferredLocation": "panel",
  "claudeCode.hideOnboarding": true,
  "security.workspace.trust.untrustedFiles": "open",
  "chat.viewSessions.enabled": false,
  "explorer.confirmDragAndDrop": false,
}
```

Some keys do nothing on the work PC because their extension is not installed: `powermode.enabled` (Power Mode), `vsintellicode.modifyConfigOnFocus` (IntelliCode) and `workbench.productIconTheme: fluent-icons` (Fluent Icons). They are harmless; VS Code greys them out.

## 4. Keybindings and snippets

The work PC has **no** `keybindings.json` and **no** user snippets. Nothing to copy. If the home PC has custom ones in `%APPDATA%\Code\User\keybindings.json` or `%APPDATA%\Code\User\snippets\`, delete them (or keep them) depending on how exact the match should be.

## 5. Fonts

`editor.fontFamily` is `JetBrains Mono, Fira Code, monospace`. Fonts are not extensions; install them in Windows:

- **JetBrains Mono**: installed on the work PC (per-user, all weights). Download from [jetbrains.com/lp/mono](https://www.jetbrains.com/lp/mono/), open `fonts/ttf`, select all, right-click → **Install**
- **Fira Code**: **not** installed on the work PC. It is only the fallback, so you can skip it

Restart VS Code after installing the font. Details in [Apps → Fonts](./apps.md#3-fonts).

## 6. Manual steps

These cannot be scripted from this page:

- **Settings Sync**: on the work PC it is on. If you turn it on at home with the same account (**Accounts menu → Backup and Sync Settings**, called **Turn on Settings Sync** in older versions), it may merge or overwrite the home settings. Decide which way first; the files on this page are the source of truth
- **Claude Code**: sign in the first time you open it ([Claude](./claude-setup.md)). `claudeCode.preferredLocation: panel` puts it in the bottom panel
- **GitHub Copilot**: the settings turn Copilot completions off for every language. If VS Code asks you to sign in to Copilot or to set up chat, you can skip it
- **Dev Containers and Container Tools**: they need **Docker Desktop** installed and running (`winget install --id Docker.DockerDesktop -e`)
- **Live Server**: `liveServer.settings.CustomBrowser: chrome` needs Google Chrome installed, or change it to your browser
- **Git Bash** as the default terminal needs Git for Windows ([Git & Node](./git-node.md))
- **Code Spell Checker (pt-BR)**: to check Portuguese, add `"cSpell.language": "en,pt-BR"` to the settings. The work PC does not set it, so it checks English only

## Done when

- [ ] `code --version` prints a version
- [ ] `code --list-extensions` prints the same 15 ids as the table above
- [ ] JetBrains Mono shows in the editor, One Dark Pro Night Flat is the theme, Symbols are the file icons
- [ ] Saving a `.js` file formats it with Prettier: single quotes, no semicolons
- [ ] A new terminal opens in **Git Bash**
- [ ] Claude Code opens in the bottom panel
