# Just Music

A tiny music player for local files on Windows. Nothing extra.

**English** · [Русский](README.ru.md)

![Just Music playing a track](assets/screenshot.png)

## Download

`just_music.exe` is in the [latest release](../../releases/latest). No installer, no runtime.

## Build

```sh
cargo build --release
```

Output: `target/release/just_music.exe` (~2 MB).

Run `just_music.exe <folder>` to open a folder at startup (otherwise use the folder button).

## Controls

| Input | Action |
| --- | --- |
| Double-click | Play a track |
| Right-click | Queue menu |
| Space | Play / pause |
| Left / Right | Seek 5 s |
| Up / Down | Volume |
| Enter in search | Play the first match |
| Esc | Clear the search |
| Media keys | Play / pause, previous, next (also from the tray) |

## Settings

One file: `%APPDATA%\JustMusic\settings.ini` — last folder, volume, shuffle. The library scan cache lives next to it in `library.cache`.

## Uninstall

Delete `just_music.exe` and the `%APPDATA%\JustMusic` folder.

## Author

Vibe-coded with DeepSeek v4.1 1017

## License

MIT — see [LICENSE](LICENSE).
