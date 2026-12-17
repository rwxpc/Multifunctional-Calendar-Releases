# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.0.8**（tag `v3.0.8`） |
| 发布日期 | 2026-12-17 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.0.8/Calendar.EXE) |
| 大小 | 67,455,935 字节 |
| SHA-256 | `3cf3285f439aa21c9de763a6a7e5618559fd0b8ed015353ecf357929612b581e` |

## 本版本更新

- ## 3.0.8 更新说明
- - 精简语言包：仅保留 `en-US.pak`、`zh-CN.pak`、`zh-TW.pak`，删除其余 52 个语言包；安装文件体积减少约 4.5 MB，安装后 locales 目录由 27 MB 降至 0.93 MB。
- - 升级安装时自动清理旧版本遗留的多余语言包。
- - 新增休眠/唤醒自愈：注册 `powerMonitor` 的 suspend / resume / lock-screen / unlock-screen 事件，挂起期间暂停数据写入，唤醒后延迟校验并重新同步。
- - 数据文件写入改为「唯一临时文件名 + 写后校验 + 失败重试」，同步循环加互斥与暂停兜底，避免休眠唤醒瞬间出现文件读写错误。
- - 唤醒后若清单数据文件损坏，自动从 `todos-log.json` 日志快照修复；启动与唤醒时清理残留 `.tmp` 文件。
- - 启动时清理本次启动之前残留的 `gov_calendar_exit.flag`，避免异常退出后新进程被误判为退出指令而立即结束。
- - 电源事件与自愈动作写入 `%TEMP%\GovCalendar-startup.log`，便于后续排查。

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
