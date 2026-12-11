# tigr-dialog

Native file/folder open/save dialogs and message boxes for Tigr programs.

## Capabilities

Install with `daomai install tigr-dialog`.  Imports depend on the target platform:

| Platform | Import | Backend |
| --- | --- | --- |
| Windows x64 | `dialog_win` | GetOpenFileNameW, SHBrowseForFolderW, MessageBoxW (comdlg32, shell32, user32) |
| Linux x64 | `dialog_linux` | zenity subprocess (`apt install zenity`) |

Both imports expose the same function signatures.

Inspired by the Rust [`rfd`](https://github.com/PolyMeilex/rfd) crate (MIT/Apache-2.0).

## API

```tigr
import dialog_win as dialog   # Windows
# import dialog_linux as dialog  # Linux

# File dialogs
path: str = dialog.open_file(title="Open", filter=["Images", "*.png;*.jpg", "All files", "*.*"])
paths: list[str] = dialog.open_files(title="Select files")
save: str = dialog.save_file(title="Save as", default_ext="txt", filter=["Text", "*.txt"])
folder: str = dialog.open_folder(title="Select folder")

# Message boxes
result: str = dialog.message("Alert", "File saved.", level="info")     # "ok"
result2: str = dialog.message("Question", "Delete?", level="question") # "yes" or "no"
ok: bool = dialog.confirm("Confirm", "Replace existing file?")
```

## Filter format

The `filter` parameter is a flat list alternating display names and glob patterns
(same as Win32 `lpstrFilter`):

```tigr
filter=["Images", "*.png;*.jpg", "Documents", "*.pdf;*.docx", "All files", "*.*"]
```

## `message()` levels

| level | Icon | Buttons |
| --- | --- | --- |
| `"info"` (default) | Information | OK |
| `"warning"` | Warning | OK |
| `"error"` | Stop / Error | OK |
| `"question"` | Question | Yes / No |

Returns `"ok"`, `"yes"`, `"no"`, or `"cancel"`.

## Dependencies

- `dialog_win` requires `tigr-win32`
- `dialog_linux` has no module dependencies (pure libc + zenity subprocess)

## Verified targets

| Target | Status |
| --- | --- |
| `windows-x64` | verified (v0.1.0) |
| `linux-x64` | stub (zenity); not yet release-verified |

## License

MIT or Apache-2.0 (your choice).  See `LICENSE-MIT` and `LICENSE-APACHE`.
