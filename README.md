# COSM — ColorOS Startup Manager

COSM 是一个面向 ColorOS 启动与后台策略配置的 APatch APM 模块。它通过读取设备现有配置、生成模块侧副本并使用 Hybrid Mount 覆盖目标文件，提供 XML / TXT 规则管理、备份、预览、应用和恢复功能。

> **版本记录：** 目前可确认存在的最高安装包版本为 **v0.3.20**。本仓库已整理 v0.1.0 至 v0.3.14 的可核实更新说明；v0.3.15 至 v0.3.20 仅有安装包记录，尚无可核实的详细变更说明，详见 [版本索引](docs/VERSIONS_AND_FEATURES.md)。

## 项目概览

| 项目 | 说明 |
|---|---|
| 项目名称 | COSM（ColorOS Startup Manager） |
| 模块类型 | APatch APM 模块 |
| 目标设备 | OnePlus Ace 5 Pro |
| 目标系统 | ColorOS 15 |
| 配置形式 | XML、TXT |
| 覆盖方式 | Hybrid Mount systemless 覆盖 |
| 管理界面 | 模块内置 WebUI；不提供独立 Android APK |

当前记录的管理范围为 15 个目标文件：3 份核心配置，以及启动目录中的 12 份扩展文件。其中 8 份 XML 提供结构化规则编辑，5 份 TXT 名单提供规则管理；其他扩展文件按原始字节进行备份、校验和可选覆盖。

## 主要功能

- **应用规则管理：** 将可识别的 XML / TXT 规则关联到已安装应用，支持应用级、规则组级和单条规则的启用状态管理。
- **设备级规则管理：** 无法关联到具体应用的规则，以及文件级开关，集中在设备级配置区域管理。
- **XML 结构化编辑：** 对已识别的 XML 节点和源文件中确实存在的属性进行编辑；嵌套规则按文件结构处理。
- **TXT 名单管理：** 支持普通包名名单和带 Section 的 SPS 配置；区分不同文件、不同 Section 中的条目。
- **逐文件覆盖选择：** 启动目录扩展文件可以单独选择是否由 COSM 提供覆盖。
- **安全配置流程：** 保存不可变源快照，支持预览、初始备份、SHA-256 校验、pending / active 配置槽和失败回滚。
- **恢复与卸载：** 支持安排恢复系统原始配置，并在重启阶段撤销模块侧覆盖；卸载脚本会尝试清理模块创建的覆盖挂载。
- **诊断与更新检查：** 后续版本加入诊断日志、日志脱敏、更新检查频率和本地更新缓存等功能。

## 管理目标

### 三份核心配置

| 文件 | 系统路径 | 用途 |
|---|---|---|
| `sys_startup_v3_config_list.xml` | `/data/oplus/os/startup/sys_startup_v3_config_list.xml` | 启动管理策略 |
| `systemConfigList.xml` | `/data/oplus/os/config/systemConfigList.xml` | 后台、任务及应用相关策略 |
| `sys_custom_osense_scene_event_config.xml` | `/my_product/etc/extension/sys_custom_osense_scene_event_config.xml` | OSense 场景事件与线程调度配置 |

### 启动目录扩展文件

以下 12 项位于 `/data/oplus/os/startup/`：

| 文件 | 处理方式 |
|---|---|
| `associate_hide_list.txt` | 原样备份、校验、可选覆盖 |
| `associate_white_list.txt` | 原样备份、校验、可选覆盖 |
| `autostart_hide_list.txt` | 原样备份、校验、可选覆盖 |
| `autostart_white_list.txt` | 原样备份、校验、可选覆盖 |
| `game_pay_monitor_config.xml` | 结构化规则编辑、备份与可选覆盖 |
| `miniprogram_manager` | 按原始内容备份和可选覆盖；不按标准单根 XML 重写 |
| `sps_list.txt` | 按 Section 管理、备份与可选覆盖 |
| `startup_dynamic_list.xml` | 结构化规则编辑、备份与可选覆盖 |
| `startup_manager.xml` | 结构化规则编辑、备份与可选覆盖 |
| `sys_rom_black_list.xml` | 结构化规则编辑、备份与可选覆盖 |
| `sys_startup_policy_config.xml` | 结构化规则编辑、备份与可选覆盖 |
| `sys_startupmanager_monitor_list.xml` | 原样备份和可选覆盖；参考文件为空，暂不提供规则编辑 |

## 工作方式

COSM 不直接改写 ColorOS 原始配置文件。规则编辑以源快照为基线，在模块数据目录中生成预览和待应用文件，再交由启动阶段完成配置切换。

1. 读取目标文件并创建不可变源快照。
2. 依据已识别的 XML / TXT 结构编辑规则。
3. 生成预览并检查文件结构。
4. 创建初始备份，保存原始内容、SHA-256 和必要的文件元数据。
5. 将新配置写入 pending 暂存目录并完成校验。
6. 重启后将有效配置切换为 active，由 Hybrid Mount 提供 systemless 覆盖。
7. 需要撤销时，安排恢复并重启，使系统重新使用原始文件。

核心数据目录：

| 内容 | 路径 |
|---|---|
| 源文件快照 | `/data/adb/cosm/source/current/` |
| 初始备份 | `/data/adb/cosm/backups/initial/` |
| 当前生效配置 | `/data/adb/cosm/active/` |
| 待应用配置 | `/data/adb/cosm/pending/` |
| XML / TXT 预览 | `/data/adb/cosm/preview/` |
| 规则选择 | `/data/adb/cosm/policy.json` |
| 挂载日志 | `/data/adb/cosm/mount.log` |

## 安装与使用

1. 确认设备具备 Root 环境，并已安装与当前系统兼容的 APatch 管理器及 Hybrid Mount。
2. 获取对应版本的 COSM APM 安装 ZIP。
3. 在 APatch 管理器中安装 ZIP。**不要通过 Recovery 刷入。**
4. 安装后打开模块 WebUI，等待文件检测完成。
5. 首次修改前，先读取当前配置并创建初始备份。
6. 在应用管理页选择规则，在配置文件页选择需要覆盖的文件。
7. 生成预览，检查修改内容与校验结果。
8. 应用配置并重启设备，使 pending 配置切换生效。
9. 撤销修改时使用“恢复系统原始配置”，然后重启完成恢复。

## 兼容性与安全边界

- 当前文档针对 **OnePlus Ace 5 Pro / ColorOS 15** 的配置结构编写。其他机型、其他 ColorOS 版本或不同分区布局不应默认视为兼容。
- 模块采用 APatch APM 生命周期脚本，并依赖 Hybrid Mount 完成实际覆盖。应用枚举的兼容回退不代表所有 Root 管理器环境都经过完整验证。
- XML 格式正确、SHA-256 一致，只能证明文件结构和内容完整，不能证明 ColorOS 私有字段的语义一定符合系统服务预期。
- 挂载状态依赖运行时 manifest 与 mountinfo 的精确核对；不同 Mount Namespace 可能看到不同的挂载视图。
- 关闭某条规则不等于关闭“保活”。不同 XML 标签可能对应不同策略，必须理解规则本身的系统含义。
- 只编辑模块明确支持的节点和属性。不要自行套用未知 XML 模板，也不要为未知字段猜测取值。
- 首次使用建议只修改少量规则，保留初始备份，并确认可以通过恢复流程回滚后再扩大修改范围。

## 文档与版本

- [更新日志](CHANGELOG.md)
- [版本与功能索引](docs/VERSIONS_AND_FEATURES.md)
- [测试与验证说明](docs/TESTING.md)
- [v0.3.20 安装包校验值](checksums/COSM-APM-v0.3.20-apatch.zip.sha256)

本仓库中的版本说明以可核实的构建记录为依据。对于只有安装包记录、尚无可靠变更说明的版本，会明确标注资料状态，不推断其功能差异。
