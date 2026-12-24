# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.1.6**（tag `v3.1.6`） |
| 发布日期 | 2026-12-24 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.1.6/Calendar.EXE) |
| 大小 | 67,914,706 字节 |
| SHA-256 | `da8a62950e9eb0c6db19c10658c41d1134f045362ea668c72b3318269efbf8d1` |

## 本版本更新

- 修复 Windows 7 覆盖安装后桌面图标与壁纸无法恢复的问题，桌面正常显示、点击系统时间可正常弹出本程序日历
- 修正 AutoRestartShell 判断：注册表值缺失（空串）时不再误判为"已禁用"，必须显式等于 1 才允许结束 explorer.exe 释放旧 ClockHook.dll 映射
- 删除 3.1.5 的 PowerShell 提权兜底重启 explorer 逻辑，避免拉起高完整性 shell 造成桌面黑屏
- 回退 3.1.4 的强制 app.exit(0) 负优化，保持任务栏 hook 安全卸载与程序退出清理流程完整
- 保留 3.1.3 的 clock-ctl.exe --stop 安全 detach、hook.state 陈旧状态清理，以及仅 Windows 7 且此前安装过 hook 时才重启 explorer 的分支逻辑
- 升级安装不丢失已有日程、提醒记录与桌面事项清单数据，Windows 10/11 不重启 explorer
- 版本号升级至 3.1.6

## 文件说明

- `version.json`：机器可读的版本清单，程序「关于 → 检查更新」首选读取此文件（版本号、下载地址、大小、SHA-256）。
- `CHANGELOG.md`：全量更新日志，新版本在最上方。
- Releases（右侧 Releases 区）：每个版本一个 tag（`vX.Y.Z`），附件为该版本安装包 `Calendar.EXE`。

## 更新检测

程序会依次读取（无需令牌，匿名可访问）：

1. `https://raw.githubusercontent.com/rwxpc/Multifunctional-Calendar-Releases/main/version.json`
2. 失败时回退 `https://api.github.com/repos/rwxpc/Multifunctional-Calendar-Releases/releases/latest`

远端版本高于本机版本时提示「有新版本」，点击下载本仓对应 Release 的 `Calendar.EXE`。

## 安装

下载 `Calendar.EXE` 后双击安装，默认安装到 `C:\Program Files\Multifunctional-Calendar`，覆盖安装不会丢失已有日程与清单数据。
