# tigr-dialog

Native dialogs for Tigr: open one or many files, save, pick a folder, message boxes and confirmations. Windows uses the system dialogs; Linux uses `zenity`.

## Install

```
daomai install tigr-dialog
```

## Quick start

```tigr
import dialog_win as dialog    # on Linux: import dialog_linux as dialog

def main() -> None:
    path: str = dialog.open_file(title="Open image", filter=["PNG files", "*.png", "All files", "*.*"])
    if path != "":
        dialog.message("Selected", path)

main()
```

## Imports

| Import | Platform | Documentation |
|---|---|---|
| `dialog_win` | Windows x64 (verified target) | [File dialogs](dialog/docs/file-dialogs.md), [message boxes](dialog/docs/messages.md) |
| `dialog_linux` | Linux x64, needs `zenity` and `tigr-posix` | [Platforms](dialog/docs/platforms.md) |

Full index: [dialog/docs/README.md](dialog/docs/README.md). Licence: MIT or Apache-2.0.
