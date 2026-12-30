# VS Code Dark 2026 for Orca

Unofficial port of VS Code's **Dark 2026** default theme for Orca, with:

- **VS Code Dark 2026** app theme — the Dark 2026 workbench palette (`#121314` editor, `#191a1b` sidebar/tabs, `#bbbebf` text, `#297aa0` primary) and Dark 2026 syntax highlighting.
- **VS Code Dark 2026** terminal theme — `#191a1b` terminal background, `#cccccc` foreground, `#bfbfbf` cursor, and a 16-color ANSI palette derived from the Dark 2026 syntax colors (red `#ff7b72`, green `#7ee787`, yellow `#ffa657`, blue `#79c0ff`, magenta `#d2a8ff`, cyan `#a5d6ff`).

Choose both the app theme and terminal theme under **Settings → Appearance**.

## Install

From a local folder:

```sh
orca plugin install ~/orca-plugins/vscode-dark-2026-theme
```

Or, once published to GitHub:

```sh
orca plugin install sharaneshwar/orca-vscode-dark-2026-theme
```

## Publish as an Orca community plugin

1. Create a public GitHub repository named `orca-vscode-dark-2026-theme` under your account and push this folder to it (tag the release `v1.0.0`).
2. Add the GitHub topic **`orca-plugin`** to the repository.
3. Orca's community catalog (https://github.com/stablyai/orca-community-plugins) picks it up automatically. See https://onorca.dev/plugins/add/ for details.
4. Keep the `publisher` in `orca-plugin.json`, the `repository` URL, and the GitHub owner consistent.

## Attribution

Theme colors and syntax rules are converted from Microsoft's VS Code [`extensions/theme-defaults/themes/2026-dark.json`](https://github.com/microsoft/vscode/blob/main/extensions/theme-defaults/themes/2026-dark.json) (extends `dark_modern.json`). VS Code is licensed under the MIT License; see [LICENSE](./LICENSE).

Visual Studio Code is a trademark of Microsoft Corporation. This port is unofficial and not endorsed by Microsoft.
