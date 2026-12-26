# COSM — ColorOS Startup Manager

COSM 是一款用于管理 ColorOS 启动与后台策略配置的 APatch APM 模块。模块读取设备现有配置，在模块数据目录中生成配置副本，并通过 Hybrid Mount 提供 systemless 覆盖。

## 项目概览

| 项目 | 说明 |
|---|---|
| 类型 | APatch APM 模块 （KernelSU部分支持，暂未完全支持）|
| 目标设备 | OnePlus Ace 5 Pro |
| 目标系统 | ColorOS 15 |
| 配置格式 | XML、TXT |
| 覆盖方式 | Hybrid Mount |
| 管理界面 | 模块内置 WebUI |

目前的配置管理范围包括 3 份核心 XML 和启动目录中的 12 份扩展文件，共 15 个目标。8 份 XML 支持结构化规则编辑，5 份 TXT 名单支持条目管理，其余文件按原始内容备份、校验和选择性覆盖。

## 功能

- 应用级、规则组级和单条 XML / TXT 规则管理。
- 设备级规则和文件级开关管理。
- XML 节点、嵌套规则及部分源文件属性编辑。
- 普通包名名单和 SPS Section 名单管理。
- 扩展文件逐项选择覆盖。
- 配置预览、初始备份、SHA-256 校验。
- pending / active 配置切换、恢复和卸载处理。
- 诊断日志、更新检查和本地更新缓存。

## 管理文件

### 核心配置

| 文件 | 系统路径 |
|---|---|
| `sys_startup_v3_config_list.xml` | `/data/oplus/os/startup/sys_startup_v3_config_list.xml` |
| `systemConfigList.xml` | `/data/oplus/os/config/systemConfigList.xml` |
| `sys_custom_osense_scene_event_config.xml` | `/my_product/etc/extension/sys_custom_osense_scene_event_config.xml` |

### 启动目录扩展文件

以下文件位于 `/data/oplus/os/startup/`：

| 文件 | 管理方式 |
|---|---|
| `associate_hide_list.txt` | 原样备份与可选覆盖 |
| `associate_white_list.txt` | 原样备份与可选覆盖 |
| `autostart_hide_list.txt` | 原样备份与可选覆盖 |
| `autostart_white_list.txt` | 原样备份与可选覆盖 |
| `game_pay_monitor_config.xml` | 结构化编辑 |
| `miniprogram_manager` | 原样备份与可选覆盖 |
| `sps_list.txt` | 按 Section 管理 |
| `startup_dynamic_list.xml` | 结构化编辑 |
| `startup_manager.xml` | 结构化编辑 |
| `sys_rom_black_list.xml` | 结构化编辑 |
| `sys_startup_policy_config.xml` | 结构化编辑 |
| `sys_startupmanager_monitor_list.xml` | 原样备份与可选覆盖 |

## 配置流程

1. 读取目标文件并保存源快照。
2. 在 WebUI 中编辑 XML / TXT 规则。
3. 生成预览并检查文件内容。
4. 创建初始备份，记录 SHA-256 和文件元数据。
5. 将配置写入 pending 目录。
6. 重启后切换为 active，由 Hybrid Mount 提供文件覆盖。
7. 使用恢复功能撤销覆盖。

主要数据目录：

| 内容 | 路径 |
|---|---|
| 源快照 | `/data/adb/cosm/source/current/` |
| 初始备份 | `/data/adb/cosm/backups/initial/` |
| 当前配置 | `/data/adb/cosm/active/` |
| 待应用配置 | `/data/adb/cosm/pending/` |
| 配置预览 | `/data/adb/cosm/preview/` |
| 规则选择 | `/data/adb/cosm/policy.json` |
| 挂载日志 | `/data/adb/cosm/mount.log` |

## 安装

COSM 使用 APatch APM 模块包。安装时在 APatch 管理器中选择对应 ZIP，由管理器完成模块安装；该 ZIP 不是 Recovery 刷机包。

首次配置前，先读取当前文件并创建初始备份。编辑规则后查看预览，应用配置并重启即可切换到新配置。恢复系统原始配置同样在重启后完成。

## 兼容性

目前项目以 OnePlus Ace 5 Pro / ColorOS 15 的配置结构为开发基准。其他设备和系统版本的适配情况以实际测试为准。

XML 解析和 SHA-256 校验用于确认配置结构与文件完整性；ColorOS 对私有字段的实际处理仍取决于系统服务。不同配置文件中的规则含义也不相同，需结合对应节点理解。

## 文档与版本

- [版本与功能索引](docs/VERSIONS_AND_FEATURES.md)
- [测试记录](docs/TESTING.md)
- [GitHub Releases（版本说明与发布文件）](https://github.com/Ing-Collection/COSM/releases)
- [v0.3.20 SHA-256](checksums/COSM-APM-v0.3.20-apatch.zip.sha256)
