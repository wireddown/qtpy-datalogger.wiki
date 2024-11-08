# 💻 Visual Studio Code

Install the [Visual Studio Code] text editor and review the [getting started tutorial]. There are also guides for [using git] and for [developing Python].

We recommend this because it is an excellent and mature general purpose programming application with syntax highlighting, debugging, and extensions.

## Recommended extensions

This table lists useful [VS Code extensions] for this project.

| Link | Reason |
|--|--|
| [donjayamanne.**git-extension-pack**] | 🔍 View and search file history <br /> 📂 Adds project manager to left-side activity bar |
| [ms-python.**python**] | 🐍 Adds IntelliSense code suggestions and navigation <br /> 🐞 Adds Python debugging and refactoring |
| [bierner.**github-markdown-preview**] | 📝 Apply GitHub's style to your markdown files |
| [charliermarsh.**ruff**] | 💅 Lint and format Python code on file-save |
| [tamasfe.**even-better-toml**] | 📑 Syntax highlighting and validation for `toml` files |
| [ms-toolsai.**jupyter**] | 📔 Use your own venv as a Jupyter kernel |

## Recommended settings

- Enable `editor.smoothScrolling`
- Enable `diffEditor.experimental.showMoves`
- Enable `diffEditor.experimental.useTrueInlineView`
- Enable `files.insertFinalNewline`
- Enable `files.trimFinalNewlines`
- Enable `files.trimTrailingWhitespace`
- Enable `workbench.list.smoothScrolling`
- Enable `terminal.integrated.copyOnSelection`
- Enable `terminal.integrated.smoothScrolling`
- Enable `terminal.integrated.stickyScroll.enabled`

# ⌨️ Windows Terminal

Install the [Windows Terminal] application and configure it for your preferences.

We recommend this because it hosts shells in tabs like a web browser and supports typical copy-paste actions.

## Recommended settings

- Automatically [copy selection to clipboard]
- [CaskaydiaCove Nerd Font] font face
  - To use this font in VS Code, set `terminal.integrated.fontFamily` to `CaskaydiaCove Nerd Font Mono`

# ⚡ PowerShell 7.x

Optionally, install [PowerShell 7.4]. This new version is named `pwsh` and installs side-by-side with the system's `powershell` console.

We recommend this because it's the newest and fastest shell for Windows.

## Recommended modules

After installing these, apply their usage instructions to the file returned by `$profile`.

- [Oh My Posh]
- [Terminal Icons]

To use these modules in VS Code, change these settings.

- Set `terminal.integrated.defaultProfile.windows` to `PowerShell`
- Apply the same changes to the VS Code profile returned by `$profile`

# 🎥 ScreenToGif

Optionally, install the [ScreenToGif] application. This tool records both the screen and mouse clicks.

We recommend this because its recordings help demonstrate program behavior.

[Visual Studio Code]: https://code.visualstudio.com
[using git]: https://code.visualstudio.com/docs/sourcecontrol/overview
[developing Python]: https://code.visualstudio.com/docs/languages/python
[VS Code extensions]: https://marketplace.visualstudio.com
[donjayamanne.**git-extension-pack**]: https://marketplace.visualstudio.com/items?itemName=donjayamanne.git-extension-pack
[ms-python.**python**]: https://marketplace.visualstudio.com/items?itemName=ms-python.python
[bierner.**github-markdown-preview**]: https://marketplace.visualstudio.com/items?itemName=bierner.github-markdown-preview
[charliermarsh.**ruff**]: https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff
[tamasfe.**even-better-toml**]: https://marketplace.visualstudio.com/items?itemName=tamasfe.even-better-toml
[ms-toolsai.**jupyter**]: https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter
[getting started tutorial]: https://code.visualstudio.com/docs/getstarted/getting-started

[Windows Terminal]: https://learn.microsoft.com/en-us/windows/terminal/install
[copy selection to clipboard]: https://learn.microsoft.com/en-us/windows/terminal/customize-settings/interaction#automatically-copy-selection-to-clipboard
[CaskaydiaCove Nerd Font]: https://learn.microsoft.com/en-us/windows/terminal/tutorials/custom-prompt-setup#install-a-nerd-font

[PowerShell 7.4]: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-7.4#installing-the-msi-package
[Oh My Posh]: https://learn.microsoft.com/en-us/windows/terminal/tutorials/custom-prompt-setup#customize-your-powershell-prompt-with-oh-my-posh
[Terminal Icons]: https://learn.microsoft.com/en-us/windows/terminal/tutorials/custom-prompt-setup#use-terminal-icons-to-add-missing-folder-or-file-icons

[ScreenToGif]: https://www.screentogif.com/downloads