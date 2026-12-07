# Fark-OS 6.0 Official Releases & Signed OTA Repository

本仓库为 **Fark-OS 6.0 (Apex) x86_64** 官方全链路 HTTPS 下载站、分类增量 OTA 源、多生态兼容扩展源、原生应用商店源与 RFC 8032 Ed25519 安全签名驱动/固件分发站。

## 当前发行版本
- **版本号**：`6.0.0` (`v6.0.0-20261207-144742`)
- **压缩引擎**：全量 SquashFS 4.0 Zstd-L5（RootFS + 全部 4 大兼容层与 Chromium 136 运行时）
- **只读 Ed25519 信任根公钥**：`05edaaf05d9de70808aea99a2f39845963b0dfa05357f6b54336aa28d77797e4`（见 [`keys/official_driver_root.pub`](keys/official_driver_root.pub)）

## 系统内置 HTTPS 索引入口
- **OTA 系统更新与扩展清单**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/version.json`（含 `.sig` 签名）
- **安全签名驱动与固件目录**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/drivers/catalog.json`（含 `.sig` 签名）
- **原生应用商店在线索引**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/apps/index.json`（含 `.sig` 签名）

## 当前 Release 二进制资产清单 (`v6.0.0-20261207-144742`)

| 文件名 | 大小 | SHA-256 (前 16 位) | 直链 |
| :--- | ---: | :--- | :--- |
| `20261207-144742-6.0.0-x86_64-full.fkupdate` | 704.18 MiB | `264d91c124a76326...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/20261207-144742-6.0.0-x86_64-full.fkupdate) |
| `20261207-144742-6.0.0-x86_64-lite.fkupdate` | 704.16 MiB | `9e5456f6ada0b58b...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/20261207-144742-6.0.0-x86_64-lite.fkupdate) |
| `20261207-144742-6.0.0-x86_64-full.iso` | 1919.15 MiB | `84bc7eaa159df9fd...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/20261207-144742-6.0.0-x86_64-full.iso) |
| `20261207-144742-6.0.0-x86_64-lite.iso` | 750.42 MiB | `e0e0ca40c3415bf9...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/20261207-144742-6.0.0-x86_64-lite.iso) |
| `farklinux.fkext` | 0.25 MiB | `ced925ee3c486763...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/farklinux.fkext) |
| `farkwin.fkext` | 117.45 MiB | `88c3f2c132599ee1...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/farkwin.fkext) |
| `farkdroid.fkext` | 921.39 MiB | `0fbb53b972af4c98...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/farkdroid.fkext) |
| `com.farkos.chromium-136.0.0-x86_64.fkapp` | 129.61 MiB | `17439553463d3f64...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.chromium-136.0.0-x86_64.fkapp) |
| `com.farkos.calc.fkapp` | 0.19 MiB | `79804fa2781d2bbd...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.calc.fkapp) |
| `com.farkos.diskmgr.fkapp` | 0.64 MiB | `80950e35aeebefa0...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.diskmgr.fkapp) |
| `com.farkos.notepad.fkapp` | 0.22 MiB | `e50171c823a360fd...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.notepad.fkapp) |
| `com.farkos.paint.fkapp` | 0.21 MiB | `9c1db43642a5b511...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.paint.fkapp) |
| `com.farkos.pdf.fkapp` | 0.26 MiB | `65b4bc988e332623...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.pdf.fkapp) |
| `com.farkos.player.fkapp` | 0.28 MiB | `bb1ec059abe43ab4...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.player.fkapp) |
| `com.farkos.taskmgr.fkapp` | 0.29 MiB | `f4b7df01f530d88b...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.taskmgr.fkapp) |
| `com.farkos.viewer.fkapp` | 0.22 MiB | `1aad4d517a492b29...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/com.farkos.viewer.fkapp) |
| `FarkSDK-v6.0-x86_64.tar.gz` | 0.18 MiB | `59e8656be702e368...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/FarkSDK-v6.0-x86_64.tar.gz) |
| `fw-regulatory.db` | 0.01 MiB | `7e236caecd939c8e...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/fw-regulatory.db) |
| `fw-regulatory.db.p7s` | 0.00 MiB | `50332f0db09b8bcc...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-144742/fw-regulatory.db.p7s) |
