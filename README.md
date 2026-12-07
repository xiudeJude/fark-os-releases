# Fark-OS 6.0 Official Releases & Signed OTA Repository

本仓库为 **Fark-OS 6.0 (Apex) x86_64** 官方锁定 HTTPS 更新源、五轨分离增量补丁站（安全/驱动/补丁/系统/软件）、兼容扩展源与 Ed25519 签名固件分发站。

## 当前发行版本
- **版本号**：`6.0.0` (`v6.0.0-20261207-161446`)
- **发布模式**：完整里程碑发版（含双版 ISO + 五轨更新）
- **跨版本去重复用**：已跳过 `11` 项未变动资产（节省 `131.93 MiB` 重复上传）
- **只读 Ed25519 信任根公钥**：`05edaaf05d9de70808aea99a2f39845963b0dfa05357f6b54336aa28d77797e4`（见 [`keys/official_driver_root.pub`](keys/official_driver_root.pub)）

## 系统硬锁定 HTTPS 索引入口
- **五轨分离 OTA 清单**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/version.json`（含 `.sig` 签名）
- **安全签名驱动与固件目录**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/drivers/catalog.json`（含 `.sig` 签名）
- **原生应用商店在线索引**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/apps/index.json`（含 `.sig` 签名）

## 本次新增上传资产清单 (`v6.0.0-20261207-161446`)

| 文件名 | 大小 | SHA-256 (前 16 位) | 直链 |
| :--- | ---: | :--- | :--- |
| `20261207-161446-6.0.0-x86_64-all-patch.fkpatch` | 4.27 MiB | `9d87ea077d055ef7...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/20261207-161446-6.0.0-x86_64-all-patch.fkpatch) |
| `20261207-161446-6.0.0-x86_64-all-system.fkpatch` | 44.52 MiB | `7323e3485fbb6283...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/20261207-161446-6.0.0-x86_64-all-system.fkpatch) |
| `com.farkos.calc-6.0.0.fkapp` | 0.19 MiB | `ad80c9e01d06c525...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.calc-6.0.0.fkapp) |
| `com.farkos.chromium-6.0.0.fkapp` | 0.28 MiB | `6993b46aef932d46...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.chromium-6.0.0.fkapp) |
| `com.farkos.diskmgr-6.0.0.fkapp` | 0.64 MiB | `8d2cba535c37a6ec...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.diskmgr-6.0.0.fkapp) |
| `com.farkos.notepad-6.0.0.fkapp` | 0.22 MiB | `ae7f157f99651c76...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.notepad-6.0.0.fkapp) |
| `com.farkos.paint-6.0.0.fkapp` | 0.21 MiB | `95c098accc693636...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.paint-6.0.0.fkapp) |
| `com.farkos.pdf-6.0.0.fkapp` | 0.26 MiB | `8ba63ef644e251e8...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.pdf-6.0.0.fkapp) |
| `com.farkos.player-6.0.0.fkapp` | 0.28 MiB | `ffde239dc387907e...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.player-6.0.0.fkapp) |
| `com.farkos.taskmgr-6.0.0.fkapp` | 0.29 MiB | `cce7338a7659a086...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.taskmgr-6.0.0.fkapp) |
| `com.farkos.viewer-6.0.0.fkapp` | 0.22 MiB | `0c42c7a393cc7b37...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.viewer-6.0.0.fkapp) |
| `farklinux.fkext` | 0.25 MiB | `b6174aa46f231b13...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/farklinux.fkext) |
| `farkwin.fkext` | 117.45 MiB | `5793e9c3fa0d33b7...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/farkwin.fkext) |
| `farkdroid.fkext` | 921.39 MiB | `a39182c08bbcff02...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/farkdroid.fkext) |
| `com.farkos.chromium-136.0.0-x86_64.fkapp` | 129.61 MiB | `f4d8bac486860b72...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/com.farkos.chromium-136.0.0-x86_64.fkapp) |
| `20261207-161446-6.0.0-x86_64-lite.fkupdate` | 704.18 MiB | `41418305b9e92076...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/20261207-161446-6.0.0-x86_64-lite.fkupdate) |
| `20261207-161446-6.0.0-x86_64-full.fkupdate` | 704.21 MiB | `e4411c2b5c8d119b...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/20261207-161446-6.0.0-x86_64-full.fkupdate) |
| `20261207-161446-6.0.0-x86_64-full.iso` | 1919.19 MiB | `02e3a33bd221119b...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/20261207-161446-6.0.0-x86_64-full.iso) |
| `20261207-161446-6.0.0-x86_64-lite.iso` | 750.45 MiB | `2861d3588f0c43bc...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/20261207-161446-6.0.0-x86_64-lite.iso) |
| `FarkSDK-v6.0-x86_64.tar.gz` | 0.18 MiB | `61a4c9197a50f3fd...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-161446/FarkSDK-v6.0-x86_64.tar.gz) |
