# Keyboard language

A fork of YASB's Language widget: the current keyboard layout on the bar. Left-click switches to the next layout, right-click opens the layout list.

```
yasbc addons install https://github.com/Omega9/omega9.language
```

By default the label is the two-letter language code (without the country code) and there is no icon. All options live in `Language.qml`.

## Install all omega9 addons at once

`install-all.ps1` installs all 17 `omega9.*` addons from GitHub using `yasbc`. Addon folders that already exist are skipped, so no files are overwritten, and `config.yaml` is not changed.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\install-all.ps1
```

Or run it directly from GitHub:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -Command "irm https://raw.githubusercontent.com/Omega9/omega9.language/main/install-all.ps1 | iex"
```

To remove all `omega9.*` addons later, run `uninstall-all.ps1`; their folders are moved to the Recycle Bin and `config.yaml` is not changed:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall-all.ps1
```
