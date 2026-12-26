# COSM 测试记录

以下为历史构建记录中明确列出的检查项目与结果。

## 检查项目

- JavaScript 语法：`node --check webroot/app.js`。
- Shell 脚本语法：`post-fs-data.sh`、`post-mount.sh`、`uninstall.sh`、`tools/check.sh`。
- ZIP 结构与 CRC 完整性。
- XML 解析、规则匹配、状态同步和配置生成。
- TXT 名单解析、SPS Section 隔离和状态同步。
- manifest 路径、SHA-256、挂载状态识别和恢复流程。
- 更新检查缓存、版本比较和失败回退。
- 诊断日志过滤、脱敏和记录格式。

## 已记录的自动化结果

| 版本 | 检查结果 |
|---|---|
| v0.3.3 | mountinfo / manifest 挂载识别模拟测试通过。 |
| v0.3.4 | 48 项 DOM / XML 逻辑测试通过。 |
| v0.3.7 | 19 项逻辑断言通过。 |
| v0.3.8 | 19 项更新逻辑断言通过。 |
| v0.3.9 | 38 项更新逻辑断言通过。 |
| v0.3.10 | 39 项更新逻辑断言通过。 |
| v0.3.11 | 应用枚举、包名解析和 Root 工具选择模拟测试通过。 |
| v0.3.12 | JavaScript / Shell 语法与 ZIP 完整性检查通过。 |
| v0.3.13 | JavaScript / Shell 语法、ZIP 和日志逻辑检查通过。 |
| v0.3.14 | 日志脱敏、历史记录规范化和挂载源匹配调整已记录。 |

## 设备验证范围

上述结果来自构建环境中的语法检查、自动化测试或模拟测试。以下项目仍需在目标设备上确认：

- Root Shell 权限、回调时序和工具可用性。
- Hybrid Mount 的目标挂载点、挂载来源和 Mount Namespace。
- SELinux context、属主、权限和系统服务读取行为。
- 重启后的 pending / active 切换。
- 恢复与卸载后的实际覆盖状态。
- ColorOS 私有 XML 字段的系统行为。

项目目标环境为 OnePlus Ace 5 Pro / ColorOS 15。不同设备和系统版本的测试结果需分别记录。
