# Platforms and troubleshooting

## Support

| Platform | Import | How it works | State |
|---|---|---|---|
| Windows x64 | `dialog_win` | comdlg32, shell32, user32 | verified target |
| Linux x64 | `dialog_linux` | runs the `zenity` command | checked with a stand-in `zenity` script, not with a real desktop |

There is no backend for other platforms.

## Requirements

**Windows:** `dialog_win` uses `tigr_win32`, which `daomai install tigr_dialog` installs as a dependency.

**Linux:** two things are needed.

1. `zenity` on the `PATH` (`apt install zenity` on Debian and Ubuntu).
2. The `posix_const` module from `tigr_posix`. It is **not** installed with `tigr_dialog`, and `tigr_posix` has no published release yet. Clone it and add it to the search path:

```text
daomai build app.tg --path path/to/tigr_posix -o app
```

## Differences

| | Windows | Linux |
|---|---|---|
| `filter` | applied | ignored |
| `default_ext` | appended when no extension is typed | ignored |
| Overwrite question in `save_file` | yes | yes (`--confirm-overwrite`) |
| `confirm` buttons | OK, Cancel | those of `zenity --question` |

## Troubleshooting

**`module posix_const not found` when building on Linux.** Add `tigr_posix` to the search path, see [Requirements](#requirements).

**Linux: no window appears and every call returns at once.** `zenity` is missing or cannot open a display. No error is raised: the file functions return `""` or `[]`, `confirm` returns `False`, a `"question"` message returns `"no"`, and the other message levels still return `"ok"`. Check that this works in the same session:

```text
zenity --info --text test
```

**Windows: a Yes/No box cannot be closed with Esc or the close button.** That is how the system box with only Yes and No behaves. Use [`confirm`](messages.md#confirm) if the user must be able to back out.

## Testing from the repository

```text
powershell -NoProfile -ExecutionPolicy Bypass -File tests\run_tests.ps1 -Compiler path\to\daomai.exe
```

The tests cover the Windows backend: the filter block, structure offsets and message boxes that close themselves after one second. They do not open the file dialogs, and there are no automated Linux tests.
