# COSM — ColorOS Startup Manager

COSM 是面向 OnePlus Ace 5 Pro / ColorOS 15 的 APatch APM 模块，用于读取、管理和 systemless 覆盖 ColorOS 启动与后台策略配置。

## 主要能力

- 管理 3 份核心 XML，以及启动目录中的扩展文件。
- 按实际 XML 结构编辑规则，支持应用级、分组级、单条规则和设备级配置。
- 对原始规则采用可逆停用方式，尽量保留原始节点内容；不猜测未知 XML 字段。
- 保存不可变源快照，生成 XML 预览，并在应用前校验文件结构与 SHA-256。
- 使用 pending / active 配置槽管理下一次启动生效的配置。
- 通过 Hybrid Mount 提供 systemless 文件覆盖，并支持恢复系统原始配置。
- 对启动目录扩展文件提供备份、校验和逐文件启停。

## 受管配置范围

核心目标包括：

- `/data/oplus/os/startup/sys_startup_v3_config_list.xml`
- `/data/oplus/os/config/systemConfigList.xml`
- `/my_product/etc/extension/sys_custom_osense_scene_event_config.xml`

启动目录扩展目标位于 `/data/oplus/os/startup/`，包括名单文件和多份 XML。具体清单以对应版本包内配置为准。

## 安装与使用

1. 在 APatch Manager 中安装对应版本的 APM ZIP；不要在 Recovery 中刷入。
2. 打开模块 WebUI，扫描并读取当前配置。
3. 首次使用先创建初始备份。
4. 修改规则后生成预览，检查无误再应用配置。
5. 新配置在下一次启动切换生效；需要撤销时使用“恢复系统原始配置”，然后重启。

## 兼容性与风险提示

- 项目针对 OnePlus Ace 5 Pro / ColorOS 15 的配置结构设计，不代表其他机型或 ColorOS 版本兼容。
- XML 能通过解析和哈希校验，不等于 ColorOS 服务一定按预期消费这些私有字段。
- Hybrid Mount 的实际挂载命名空间、系统服务读取行为和开机结果仍应在目标设备上验证。
- 修改启动与后台策略可能影响应用启动、推送、后台运行和系统稳定性。操作前务必保留可用备份。

## 版本资料

仓库中的历史版本说明与变更记录会标明各自覆盖的版本范围。不要把旧版源码归档误认为当前最新版源码。

当前已核实的历史文档覆盖到 v0.3.4；资料库另有 v0.3.20 安装包记录，但该 ZIP 的原始字节当前无法从资料库读取，因此暂未将其作为仓库源码或 GitHub Release 附件发布。
