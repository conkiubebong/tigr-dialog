# Message boxes

## message

`message(title: str, text: str, level: str = "info") -> str`

| `level` | Buttons on Windows | Returns |
|---|---|---|
| `"info"` (default) | OK | `"ok"` |
| `"warning"` | OK | `"ok"` |
| `"error"` | OK | `"ok"` |
| `"question"` | Yes, No | `"yes"` or `"no"` |

Any other `level` is treated as `"info"`. The Windows backend returns `"cancel"` if Windows reports none of OK, Yes or No.

```tigr
import dialog_win as dialog

def main() -> None:
    dialog.message("Export", "Export finished.")
    dialog.message("Disk", "Less than 1 GB free.", level="warning")
    answer: str = dialog.message("Delete", "Delete this file?", level="question")
    if answer == "yes":
        print("deleting")
    else:
        print("kept")

main()
```

## confirm

`confirm(title: str, text: str) -> bool`

Asks a question and returns `True` only when the user accepts. On Windows the buttons are OK and Cancel; on Linux it is the zenity question dialog.

```tigr
import dialog_win as dialog

def main() -> None:
    if dialog.confirm("Quit", "Discard unsaved changes?"):
        print("quitting")
    else:
        print("staying")

main()
```
