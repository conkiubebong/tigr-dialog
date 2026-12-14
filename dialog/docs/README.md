# tigr-dialog documentation

Native file, folder and message dialogs for Tigr programs.

- [File and folder dialogs](file-dialogs.md): open one or many files, save, pick a folder, filters.
- [Message boxes](messages.md): information, warnings, errors, yes/no and OK/Cancel questions.
- [Platforms and troubleshooting](platforms.md): Windows and Linux differences, requirements, testing.

## Which import to use

There is one import per platform, both with the same function names and signatures.

| Import | Platform |
|---|---|
| `dialog_win` | Windows x64 |
| `dialog_linux` | Linux x64, needs zenity |

Import it under one name so the rest of the program reads the same on both:

```tigr
import dialog_win as dialog    # on Linux: import dialog_linux as dialog

def main() -> None:
    dialog.message("tigr-dialog", "Hello")

main()
```

Every call blocks until the user closes the dialog.
