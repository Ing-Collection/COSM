# COSM 版本与功能

版本发布说明和更新内容统一放在 [GitHub Releases](https://github.com/Ing-Collection/COSM/releases)。本页保留项目当前功能范围和版本资料概况。

## 版本资料

- 当前资料中最新的安装包版本：**v0.3.20**。
- 已取得详细构建记录的版本：v0.1.0–v0.3.14。
- v0.3.15–v0.3.20 的安装包记录已存在，对应变更说明资料暂缺。
- 历史源码整合归档覆盖 v0.1.0–v0.3.2，并包含 v0.3.2 的构建快照。
- 当前 GitHub 仓库尚未同步全部历史源码与安装包。

## 当前功能范围

### 配置文件

- 3 份核心 XML。
- `/data/oplus/os/startup/` 下 12 份扩展文件。
- 共计 15 个受管目标。

### 规则管理

- 8 份 XML 支持结构化规则编辑。
- 5 份 TXT 名单支持条目管理，其中 `sps_list.txt` 按 Section 分段处理。
- 其他扩展文件按原始内容备份、完整性校验和逐文件覆盖选择处理。
- `miniprogram_manager` 按实际内容识别为 XML。
- `sys_startupmanager_monitor_list.xml` 的参考文件为空，当前按原始文件管理。

### 配置应用

1. 读取系统文件并保存源快照。
2. 编辑 XML / TXT 规则。
3. 生成预览并检查配置。
4. 创建初始备份，记录 SHA-256 和文件元数据。
5. 写入 pending 配置并校验 manifest。
6. 重启时切换 active 配置。
7. 由 Hybrid Mount 提供 systemless 覆盖。
8. 通过恢复流程撤销覆盖。

## 兼容性

- 开发基准为 OnePlus Ace 5 Pro / ColorOS 15。
- APatch APM 生命周期脚本负责配置准备与状态切换；Hybrid Mount metamodule 执行实际挂载。
- 应用枚举包含跨管理器回退路径，实际适配范围以设备测试为准。
- XML 解析和哈希校验用于检查配置结构与文件完整性，系统服务对私有字段的实际行为以设备测试为准。

## 最新包校验

v0.3.20 SHA-256：

```text
69026ffeb6423be97f7de6ae9a94a91e34667855a38ab256220595001a4c652e  COSM-APM-v0.3.20-apatch.zip
```

对应文件：[v0.3.20 校验值](../checksums/COSM-APM-v0.3.20-apatch.zip.sha256)。
