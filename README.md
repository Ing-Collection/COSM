# COSM — ColorOS Startup Manager

COSM（ColorOS 应用权限管理）是面向 ColorOS 的 Root 模块，用于管理应用自启动、关联启动和后台运行等系统策略配置。项目提供配置读取、规则编辑、变更预览、备份校验、应用与恢复能力。

<badge />

## 当前版本

**v0.4.2** · `versionCode 419` · 正式版

- [查看 v0.4.2 正式版及历史 Beta Releases](https://github.com/Ing-Collection/COSM/releases)
- [查看版本更新记录](docs/VERSIONS_AND_FEATURES.md)
- [查看测试范围与验证状态](docs/TESTING.md)

## 功能概览

- 管理 ColorOS 启动与后台策略相关 XML / TXT 配置。
- 支持结构化 XML 规则编辑及 TXT 名单管理。
- 提供配置预览、源文件快照、初始备份与 SHA-256 校验。
- 采用 pending / active 配置状态切换，支持恢复与卸载清理。
- 提供诊断日志及挂载状态检查。
- 支持 APatch 环境，并针对 KernelSU 等环境提供检测与适配逻辑；具体挂载能力取决于设备上的元模块。

## 管理范围

当前配置清单覆盖 3 份核心配置和启动目录中的 12 份扩展文件，共 15 个目标。具体文件路径、编辑方式与策略说明以发布包内文档和设备实际文件为准。

## 配置工作流程

1. 读取设备当前配置并保存源快照。
2. 在 WebUI 中选择文件并编辑规则。
3. 生成预览，检查即将写入的内容。
4. 创建初始备份并记录文件哈希及元数据。
5. 将变更写入 pending 配置并执行校验。
6. 按模块启动流程切换配置状态，由设备上的挂载后端提供 systemless 覆盖。
7. 如需撤销变更，使用恢复流程并重启完成切换。

## 安装与使用

1. 从 [GitHub Releases](https://github.com/Ing-Collection/COSM/releases) 下载正式版安装包。
2. 在设备对应的 Root 模块管理器中安装 ZIP。该文件是模块安装包，不是 Recovery 刷机包。
3. 首次修改前读取系统文件并创建初始备份。
4. 编辑规则后先查看预览，再应用配置。
5. 按提示重启，使待应用配置生效。

不要在未确认备份可用、目标文件正确的情况下批量修改系统策略。

## 兼容性与验证

- 主要开发目标：ColorOS 15。
- 模块安装和挂载依赖设备上的 Root 管理器、活动元模块及其版本。
- KernelSU + Magic Mount-rs 尚未完成真机验证。
- v0.4.2 尚未完成 APatch + Hybrid Mount 6.3.0 的正式版重新真机回归。
- 自动化测试通过不等于已覆盖所有设备、系统版本和挂载组合。

## 项目文档

- [版本与功能索引](docs/VERSIONS_AND_FEATURES.md)
- [测试记录与验证边界](docs/TESTING.md)
- [历史版本说明](https://github.com/Ing-Collection/COSM/releases)

## 反馈

遇到问题时，请在 GitHub Issues 中提供设备型号、ColorOS 版本、Root 管理器与元模块版本，以及 COSM 诊断日志。提交日志前请检查并移除可能包含个人信息的内容。

## 许可

请以仓库中的 [LICENSE](LICENSE) 文件为准。
