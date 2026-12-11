# tigr-dialog

Native OS dialogs for Tigr: file picker, folder picker, save-as, message box, and confirm. Windows uses comdlg32/shell32/user32; Linux uses zenity.

## Install

```
daomai install tigr-dialog
```

## Quick start

```tigr
import dialog_win as dialog   # Windows
# import dialog_linux as dialog  # Linux

# Open a single file
path: str = dialog.open_file(title="Open Image", filter=["PNG files", "*.png", "All files", "*.*"])
if path != "":
    print("Selected: " + path)

# Ask the user a question
answer: str = dialog.message("Confirm", "Delete this file?", level="question")
if answer == "yes":
    print("Deleting...")

# Save dialog
out: str = dialog.save_file(title="Save As", default_ext="txt")
```

## API

### `open_file(title: str = "Open", filter: list[str] = []) -> str`
Show a single-file open dialog. Returns the chosen path, or `""` on cancel. `filter` alternates display names and patterns: `["Images", "*.png;*.jpg", "All files", "*.*"]`.

### `open_files(title: str = "Open", filter: list[str] = []) -> list[str]`
Show a multiselect open dialog. Returns selected paths, or `[]` on cancel.

### `save_file(title: str = "Save", default_ext: str = "", filter: list[str] = []) -> str`
Show a save-as dialog. Returns the chosen path, or `""` on cancel. `default_ext` is appended when the user omits one (e.g. `"txt"`).

### `open_folder(title: str = "Select Folder") -> str`
Show a folder picker. Returns the chosen path, or `""` on cancel.

### `message(title: str, text: str, level: str = "info") -> str`
Show a message box. `level` is `"info"`, `"warning"`, `"error"`, or `"question"`. Returns `"ok"`, `"yes"`, `"no"`, or `"cancel"`.

### `confirm(title: str, text: str) -> bool`
Show an OK / Cancel dialog. Returns `True` when the user clicks OK.

## Platform support

| Platform | Status |
|----------|--------|
| Windows x64 | ✅ |
| Linux x64 | ✅ (requires zenity) |
| Android ARM64 | ❌ |

## License
MIT or Apache-2.0 — see LICENSE files.
