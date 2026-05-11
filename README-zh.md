# cybutils

一组 **Bash** 命令行工具，用于调用 **Cyb** 的 HTTP 接口：图库、OCR、语音、Text2SQL。  
实现上主要依赖 **`curl`**、**`jq`**，以及 **`shlib-import` / `cliboot`** 做参数解析与帮助（与 Bodz 其他 shell 工具一致）。

## 安装内容

Meson 会把 **15 个脚本** 安装到 `bindir`（例如 `/usr/bin`）：

| 命令 | 作用 |
|------|------|
| `imgput`、`imgupdate`、`imgdel`、`imgsearch` | 图库相关 API |
| `ocr`、`ocr-ppocr`、`ocr-languages`、`ocr-health`、`ocr-health-ppocr` | OCR API |
| `speech2text`、`speechsynth`、`speechdownload` | 语音 API |
| `txt2sql`、`txt2sql-models`、`txt2sql-heartbeat` | Text2SQL API |

公共 **`curl`** 封装在 **`${prefix}/share/cybutils/common`**（Debian 上为 `/usr/share/cybutils/common`）。  
安装后的脚本会 source 该路径；若直接在仓库的 `scripts/` 目录运行，则优先使用同目录下的 `common`。

每个命令对应 **man 手册**（第 1 节）以及 **`bash-completion`** 下的补全文件。

## 仓库结构

- `scripts/` — 各命令源码及 `common`
- `man/*.1.in` — man 模板（配置时替换 `@PROJECT_*@`）
- `completions/` — 与命令同名的补全脚本
- `meson.build` — 安装规则及辅助目标（`look`、`install-symlinks` 等）
- `debian/` — Debian 打包（`Architecture: all`）

## 运行依赖

- **Bash**
- **`curl`**、**`jq`**
- 提供 **`shlib-import`** / **`cliboot`** 的环境（尚未写入 Debian `Depends`，请按你的 Bodz / shell 库包自行安装）

默认服务地址在 `scripts/common` 中（`SERVICE_URL` / `API_BASE_URL`）；也可用 `-S` / `--service-url` 或环境变量覆盖。

## 构建与安装

构建依赖：**Meson**、**Ninja**（无需 C 编译器）。

```bash
meson setup build
meson compile -C build
DESTDIR=/tmp/stage meson install -C build
```

查看安装目录树：

```bash
ninja -C build look
```

若你习惯固定构建目录（例如本机上的 `/build`）：

```bash
meson setup /build
meson compile -C /build
sudo meson install -C /build
```

开发时可用 symlink 挂到当前 prefix（具体路径见 `meson.build`）：

```bash
ninja -C build install-symlinks
ninja -C build uninstall-symlinks
```

## Debian 包

```bash
dpkg-buildpackage -us -uc
```

生成 **`all`** 架构包：脚本、`common`、手册与补全。

## 许可证

Copyright (C) 2026 Lenik（`cybutils@bodz.net`）

**AGPL-3.0-or-later**。详见 `LICENSE` 全文及补充条款。
