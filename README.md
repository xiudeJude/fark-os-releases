# Fark-OS 6.0 Official Releases & Signed OTA Repository

本仓库为 **Fark-OS 6.0 (Apex) x86_64** 官方锁定 HTTPS 更新源、五轨分离增量补丁站（安全/驱动/补丁/系统/软件）、兼容扩展源与 Ed25519 签名固件分发站。

## 当前发行版本
- **版本号**：`6.0.0` (`v6.0.0-20261207-210855`)
- **发布模式**：轻量五轨分离 OTA 发版（跳过 ISO 与未改动大包）
- **跨版本去重复用**：已跳过 `15` 项未变动资产（节省 `1300.63 MiB` 重复上传）
- **只读 Ed25519 信任根公钥**：`05edaaf05d9de70808aea99a2f39845963b0dfa05357f6b54336aa28d77797e4`（见 [`keys/official_driver_root.pub`](keys/official_driver_root.pub)）

## 系统硬锁定 HTTPS 索引入口
- **五轨分离 OTA 清单**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/version.json`（含 `.sig` 签名）
- **安全签名驱动与固件目录**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/drivers/catalog.json`（含 `.sig` 签名）
- **原生应用商店在线索引**：`https://raw.githubusercontent.com/xiudeJude/fark-os-releases/main/apps/index.json`（含 `.sig` 签名）

## 本次新增上传资产清单 (`v6.0.0-20261207-210855`)

| 文件名 | 大小 | SHA-256 (前 16 位) | 直链 |
| :--- | ---: | :--- | :--- |
| `20261207-210855-6.0.0-x86_64-all-patch.fkpatch` | 3.79 MiB | `1b413f308c328a71...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-210855/20261207-210855-6.0.0-x86_64-all-patch.fkpatch) |
| `20261207-210855-6.0.0-x86_64-all-system.fkpatch` | 30.59 MiB | `005a2e2ac61f31da...` | [下载](https://github.com/xiudeJude/fark-os-releases/releases/download/v6.0.0-20261207-210855/20261207-210855-6.0.0-x86_64-all-system.fkpatch) |
