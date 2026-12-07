# Fark-OS 6.0 Official Releases & Signed OTA Repository

本仓库为 **Fark-OS 6.0 (Apex) x86_64** 官方锁定 HTTPS 更新源、五轨分离增量补丁站（安全/驱动/补丁/系统/软件）、兼容扩展源与 Ed25519 签名固件分发站。

## 当前发行版本
- **版本号**：`6.0.0` (`v6.0.0-20261207-222852`)
- **发布模式**：轻量五轨分离 OTA 发版（跳过 ISO 与未改动大包）
- **跨版本去重复用**：已跳过 `16` 项未变动资产（节省 `1454.68 MiB` 重复上传）
- **只读 Ed25519 信任根公钥**：`05edaaf05d9de70808aea99a2f39845963b0dfa05357f6b54336aa28d77797e4`（见 [`keys/official_driver_root.pub`](keys/official_driver_root.pub)）

## 系统硬锁定 HTTPS 索引入口
- **五轨分离 OTA 清单**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/version.json`（含 `.sig` 签名）
- **安全签名驱动与固件目录**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/drivers/catalog.json`（含 `.sig` 签名）
- **原生应用商店在线索引**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/apps/index.json`（含 `.sig` 签名）

## 本次新增上传资产清单 (`v6.0.0-20261207-222852`)

| 文件名 | 大小 | SHA-256 (前 16 位) | 直链 |
| :--- | ---: | :--- | :--- |
| `20261207-222852-6.0.0-x86_64-all-patch.fkpatch` | 4.51 MiB | `28571d4e31bf71b1...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-222852/20261207-222852-6.0.0-x86_64-all-patch.fkpatch) |
| `20261207-222852-6.0.0-x86_64-all-system.fkpatch` | 30.59 MiB | `347fd1891d1eca88...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-222852/20261207-222852-6.0.0-x86_64-all-system.fkpatch) |
| `com.farkos.flclash-0.9.5-x86_64.fkapp` | 154.06 MiB | `582f53e90e6d0d6b...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-222852/com.farkos.flclash-0.9.5-x86_64.fkapp) |
