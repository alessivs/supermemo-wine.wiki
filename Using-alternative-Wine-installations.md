The **standalone Winetricks verbs**, since v20200501.0.0 (May 1st, 2020), support a custom `WINE` environment variable. This support is embedded in all the `.verb` files. Please re-download as needed.

The `WINE` environment variable allows specifying the path to the `wine` executable.

For example, if you use `wine-staging` for all your cool games and appz, but would prefer to use `wine-stable` with SuperMemo, and the executable for the stable edition is not in your path, you can specify:

```sh
env WINE=/opt/wine-stable/bin/wine WINEARCH=win32 [...] winetricks [...]
```

when installing SuperMemo.

The Wine edition preference is respected when running SuperMemo as long as it is done from the created `.desktop` shortcut.

On desktop systems, the `.desktop` shortcut shows as a convenient entry under the desktop menu's Education category; otherwise, it is located in `~/.local/share/applications`.