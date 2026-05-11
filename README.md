# cybutils

Bash command-line tools that talk to **Cyb** HTTP APIs: image gallery, OCR, speech, and Text2SQL.  
They are thin wrappers around **`curl`** and **`jq`**, with option parsing and help from **`shlib-import` / `cliboot`** (same stack as other Bodz shell tools).

## What is installed

Meson installs **15 scripts** into `bindir` (for example `/usr/bin`):

| Command | Role |
|--------|------|
| `imgput`, `imgupdate`, `imgdel`, `imgsearch` | Gallery image API |
| `ocr`, `ocr-ppocr`, `ocr-languages`, `ocr-health`, `ocr-health-ppocr` | OCR API |
| `speech2text`, `speechsynth`, `speechdownload` | Speech API |
| `txt2sql`, `txt2sql-models`, `txt2sql-heartbeat` | Text2SQL API |

Shared **`curl`** helpers live in **`${prefix}/share/cybutils/common`** (on Debian: `/usr/share/cybutils/common`).  
The installed scripts source that path; a checkout under `scripts/` still loads `./common` next to the script.

Each command has a **man page** in section 1 (`man imgput`, etc.) and a **bash-completion** snippet under `share/bash-completion/completions/`.

## Layout

- `scripts/` — source for the commands plus `common`
- `man/*.1.in` — man page templates (`@PROJECT_*@` substituted at configure time)
- `completions/` — one completion file per command name
- `meson.build` — install rules and helper targets (`look`, `install-symlinks`, `uninstall-symlinks`)
- `debian/` — Debian packaging (`Architecture: all`)

## Runtime dependencies

- **Bash**
- **`curl`**, **`jq`**
- **`shlib-import`** and **`cliboot`** on `PATH` (not declared in Debian `Depends` yet; install your Bodz / shell library package that provides them)

Default API base URL is set in `scripts/common` (`SERVICE_URL` / `API_BASE_URL`); override with `-S` / `--service-url` or environment.

## Build and install

Build dependencies: **Meson** and **Ninja** (no C compiler).

```bash
meson setup build
meson compile -C build
DESTDIR=/tmp/stage meson install -C build
```

Optional: inspect the staged tree:

```bash
ninja -C build look
```

If you use a fixed build directory (for example `/build` on your machines):

```bash
meson setup /build
meson compile -C /build
sudo meson install -C /build
```

Developer symlinks into your prefix (see `meson.build` for exact paths):

```bash
ninja -C build install-symlinks    # needs sudo
ninja -C build uninstall-symlinks
```

## Debian package

```bash
dpkg-buildpackage -us -uc
```

Produces an **`all`** architecture package: scripts, `common`, man pages, and completions.

## License

Copyright (C) 2026 Lenik (`cybutils@bodz.net`)

Licensed under **AGPL-3.0-or-later**.  
This project explicitly opposes AI exploitation and AI hegemony, and rejects mindless MIT-style licensing and politically naive BSD-style licensing.  
See `LICENSE` for the full text and supplemental terms.
