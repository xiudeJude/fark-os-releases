# Fark-OS 6.0 Official Releases & Signed OTA Repository

本仓库为 **Fark-OS 6.0 (Apex) x86_64** 官方全链路 HTTPS 下载站、分类增量 OTA 源、多生态兼容扩展源、原生应用商店源与 RFC 8032 Ed25519 安全签名驱动/固件分发站。

## 当前发行版本
- **版本号**：`6.0.0` (`v6.0.0-20261207-082314`)
- **压缩引擎**：全量 SquashFS 4.0 Zstd-L5（RootFS + 全部 4 大兼容层与 Chromium 136 运行时）
- **只读 Ed25519 信任根公钥**：`05edaaf05d9de70808aea99a2f39845963b0dfa05357f6b54336aa28d77797e4`（见 [`keys/official_driver_root.pub`](keys/official_driver_root.pub)）

## 系统内置 HTTPS 索引入口
- **OTA 系统更新与扩展清单**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/version.json`（含 `.sig` 签名）
- **安全签名驱动与固件目录**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/drivers/catalog.json`（含 `.sig` 签名）
- **原生应用商店在线索引**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/apps/index.json`（含 `.sig` 签名）

## 当前 Release 二进制资产清单 (`v6.0.0-20261207-082314`)

| 文件名 | 大小 | SHA-256 (前 16 位) | 直链 |
| :--- | ---: | :--- | :--- |
| `20261207-082314-6.0.0-x86_64-full.fkupdate` | 722.93 MiB | `530e8ffaada44524...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/20261207-082314-6.0.0-x86_64-full.fkupdate) |
| `20261207-082314-6.0.0-x86_64-lite.fkupdate` | 722.92 MiB | `5cf72d68f9d62d09...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/20261207-082314-6.0.0-x86_64-lite.fkupdate) |
| `20261207-082314-6.0.0-x86_64-full.iso` | 1935.15 MiB | `d28cad62d292ec9e...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/20261207-082314-6.0.0-x86_64-full.iso) |
| `20261207-082314-6.0.0-x86_64-lite.iso` | 766.46 MiB | `e7d80e89a82445b7...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/20261207-082314-6.0.0-x86_64-lite.iso) |
| `farklinux.fkext` | 0.25 MiB | `091d38ce1e912279...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/farklinux.fkext) |
| `farkwin.fkext` | 117.45 MiB | `688262d11c45087a...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/farkwin.fkext) |
| `farkdroid.fkext` | 921.38 MiB | `75b1865aa05f1982...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/farkdroid.fkext) |
| `com.farkos.chromium-136.0.0-x86_64.fkapp` | 129.59 MiB | `008987f1f55f3d79...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.chromium-136.0.0-x86_64.fkapp) |
| `com.farkos.calc.fkapp` | 0.19 MiB | `091ba46f47e0e786...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.calc.fkapp) |
| `com.farkos.diskmgr.fkapp` | 0.60 MiB | `f44acb91aee99702...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.diskmgr.fkapp) |
| `com.farkos.notepad.fkapp` | 0.21 MiB | `3678074013f6e76d...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.notepad.fkapp) |
| `com.farkos.paint.fkapp` | 0.21 MiB | `3d35fe33bce7b9e3...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.paint.fkapp) |
| `com.farkos.pdf.fkapp` | 0.25 MiB | `4cfd0c11e78d434b...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.pdf.fkapp) |
| `com.farkos.player.fkapp` | 0.27 MiB | `1232fcab36481dcb...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.player.fkapp) |
| `com.farkos.taskmgr.fkapp` | 0.26 MiB | `113e35553201feea...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.taskmgr.fkapp) |
| `com.farkos.viewer.fkapp` | 0.21 MiB | `ef92e1a97c9561e7...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/com.farkos.viewer.fkapp) |
| `FarkSDK-v6.0-x86_64.tar.gz` | 0.17 MiB | `5283169e6f52b9ce...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/FarkSDK-v6.0-x86_64.tar.gz) |
| `fw-regulatory.db` | 0.01 MiB | `7e236caecd939c8e...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/fw-regulatory.db) |
| `fw-regulatory.db.p7s` | 0.00 MiB | `50332f0db09b8bcc...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-082314/fw-regulatory.db.p7s) |
