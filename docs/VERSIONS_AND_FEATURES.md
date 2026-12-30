# COSM 版本与功能

版本发布说明、安装包和 SHA-256 校验信息统一以 [GitHub Releases](https://github.com/Ing-Collection/COSM/releases) 为准。本页记录当前版本状态及项目功能范围。

## 当前版本

- 正式版：**v0.4.2**
- versionCode：**419**
- 发布渠道：GitHub Releases
- 当前正式版安装包：APatch 模块 ZIP

## v0.4.2 功能范围

### 配置管理

- 管理 ColorOS 启动与后台策略相关 XML / TXT 文件。
- 支持结构化 XML 规则编辑、TXT 名单条目管理及扩展文件选择性覆盖。
- 提供配置预览、源快照、初始备份和 SHA-256 完整性校验。
- 使用 pending / active 状态管理待应用配置。
- 支持恢复流程与卸载阶段的配置清理。

### 挂载与环境识别

- 改进 APatch、KernelSU 等 Root 环境的识别逻辑。
- 增加活动元模块识别，降低挂载后端判断错误的风险。
- 改进模块实际目录及更新目录的卸载路径识别。
- 挂载执行依赖设备上实际安装并启用的元模块。

### 安全与稳定性

- 对 TOML 顶层重复键进行检查，避免配置歧义。
- 卸载阶段通过 SHA-256 所有权校验保护用户手动修改的配置。
- 增加 Root 环境识别、活动元模块识别、卸载路径及 WebUI Tab 可见性等自动化测试。

## 配置目标

当前项目配置清单包括 3 份核心配置及启动目录下 12 份扩展文件，共 15 个目标。具体目标清单、设备路径和编辑方式应以对应版本安装包中的实际文件及设备配置为准。

## 历史版本

v0.4.2 的 Beta1–Beta15 和正式版更新说明均保留在 [GitHub Releases](https://github.com/Ing-Collection/COSM/releases)。请以各 Release 页面中的说明和校验值为准，不要仅凭文件名判断安装包是否完整。

## 兼容性状态

- 主要开发目标：ColorOS 15。
- APatch 与 Hybrid Mount 的实际兼容性需结合设备及元模块版本验证。
- KernelSU + Magic Mount-rs 尚未完成真机验证。
- v0.4.2 尚未完成 APatch + Hybrid Mount 6.3.0 的正式版重新真机回归。

自动化测试、Shell/JavaScript 语法检查和 ZIP 完整性检查不能替代目标设备上的挂载、重启、恢复与卸载测试。
