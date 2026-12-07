# Fark-OS 6.0 Official Releases & Signed OTA Repository

本仓库为 **Fark-OS 6.0 (Apex) x86_64** 官方全链路 HTTPS 下载站、分类增量 OTA 源、多生态兼容扩展源、原生应用商店源与 RFC 8032 Ed25519 安全签名驱动/固件分发站。

## 当前发行版本
- **版本号**：`6.0.0` (`v6.0.0-20261207-132620`)
- **压缩引擎**：全量 SquashFS 4.0 Zstd-L5（RootFS + 全部 4 大兼容层与 Chromium 136 运行时）
- **只读 Ed25519 信任根公钥**：`05edaaf05d9de70808aea99a2f39845963b0dfa05357f6b54336aa28d77797e4`（见 [`keys/official_driver_root.pub`](keys/official_driver_root.pub)）

## 系统内置 HTTPS 索引入口
- **OTA 系统更新与扩展清单**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/version.json`（含 `.sig` 签名）
- **安全签名驱动与固件目录**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/drivers/catalog.json`（含 `.sig` 签名）
- **原生应用商店在线索引**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/apps/index.json`（含 `.sig` 签名）

## 当前 Release 二进制资产清单 (`v6.0.0-20261207-132620`)

| 文件名 | 大小 | SHA-256 (前 16 位) | 直链 |
| :--- | ---: | :--- | :--- |
| `20261207-132620-6.0.0-x86_64-full.fkupdate` | 704.16 MiB | `93e9f83766ad587c...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/20261207-132620-6.0.0-x86_64-full.fkupdate) |
| `20261207-132620-6.0.0-x86_64-lite.fkupdate` | 704.14 MiB | `dac7b4b42d6c2763...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/20261207-132620-6.0.0-x86_64-lite.fkupdate) |
| `20261207-132620-6.0.0-x86_64-full.iso` | 1919.11 MiB | `9b88b8c585829d22...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/20261207-132620-6.0.0-x86_64-full.iso) |
| `20261207-132620-6.0.0-x86_64-lite.iso` | 750.39 MiB | `3c8c4becc42cde93...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/20261207-132620-6.0.0-x86_64-lite.iso) |
| `farklinux.fkext` | 0.25 MiB | `226ba7fafb3c290f...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/farklinux.fkext) |
| `farkwin.fkext` | 117.45 MiB | `7793a0bcca156418...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/farkwin.fkext) |
| `farkdroid.fkext` | 921.38 MiB | `be5bcfedd4390138...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/farkdroid.fkext) |
| `com.farkos.chromium-136.0.0-x86_64.fkapp` | 129.61 MiB | `2acf1c0d5dffe4f9...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.chromium-136.0.0-x86_64.fkapp) |
| `com.farkos.calc.fkapp` | 0.19 MiB | `ec10bf40f1b0d15b...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.calc.fkapp) |
| `com.farkos.diskmgr.fkapp` | 0.64 MiB | `6d4db46bfc2a2cdb...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.diskmgr.fkapp) |
| `com.farkos.notepad.fkapp` | 0.22 MiB | `15ebff1eb1caf27c...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.notepad.fkapp) |
| `com.farkos.paint.fkapp` | 0.21 MiB | `3602abe19316780c...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.paint.fkapp) |
| `com.farkos.pdf.fkapp` | 0.26 MiB | `e1556182b4462f4d...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.pdf.fkapp) |
| `com.farkos.player.fkapp` | 0.28 MiB | `26a1e895009c0fd1...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.player.fkapp) |
| `com.farkos.taskmgr.fkapp` | 0.29 MiB | `cd9dd40fddb0a0c6...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.taskmgr.fkapp) |
| `com.farkos.viewer.fkapp` | 0.22 MiB | `d48e71169245984e...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/com.farkos.viewer.fkapp) |
| `FarkSDK-v6.0-x86_64.tar.gz` | 0.18 MiB | `aae83c6b400a09e1...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/FarkSDK-v6.0-x86_64.tar.gz) |
| `fw-regulatory.db` | 0.01 MiB | `7e236caecd939c8e...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/fw-regulatory.db) |
| `fw-regulatory.db.p7s` | 0.00 MiB | `50332f0db09b8bcc...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-132620/fw-regulatory.db.p7s) |
