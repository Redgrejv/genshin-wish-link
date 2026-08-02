# genshin-wish-link

A Linux port of [`getlink.ps1`](https://gist.github.com/MadeBaruna/1d75c1d37d19eca71591ec8a31178235)
by [MadeBaruna](https://github.com/MadeBaruna) — the PowerShell script commonly used to extract the
Genshin Impact wish (gacha) history `authkey` URL for tools like [paimon.moe](https://paimon.moe).

The original script only works on native Windows. This version reimplements the same logic in
Python 3 for Linux setups running Genshin Impact through Steam Play (Proton).

## What it does

1. Locates `output_log.txt` inside the game's Proton prefix under
   `steamapps/compatdata/*/pfx/.../AppData/LocalLow/miHoYo/Genshin Impact/` (scanning all detected
   Steam library folders, including Flatpak Steam).
2. Parses the log for the game's install path and resolves it from a Windows-style path to the real
   Linux path via the prefix's `dosdevices` drive symlinks.
3. Finds the most recently modified `webCaches` version folder and copies its
   `Cache/Cache_Data/data_2` file.
4. Splits the cache dump and scans it for `webview_gacha` URL fragments (the same landmark string the
   original script looks for).
5. Validates each candidate against the official `getGachaLog` API until one responds with
   `retcode == 0`.
6. Prints the working wish history URL and copies it to the clipboard automatically — trying
   `wl-copy`, `xclip`, `xsel`, and falling back to KDE Klipper over D-Bus (`qdbus6`/`qdbus`) if none
   of those tools are installed.

## Requirements

- Genshin Impact installed and run through Steam + Proton at least once, with the in-game wish
  history screen opened (this is what populates the log/cache data the script reads).
- Python 3 (no extra pip dependencies).
- Optional, for automatic clipboard copy: `wl-clipboard`, `xclip`, `xsel`, or a running KDE Klipper
  instance (already included with Plasma).

## Usage

```bash
./genshin-wish-link          # global/SEA servers (default)
./genshin-wish-link china    # China servers
```

The script prints the resolved wish history URL to stdout and status messages to stderr. If a
clipboard tool is available, the URL is copied automatically.

## License

This project is released under an open license — see [LICENSE](LICENSE) (MIT).
