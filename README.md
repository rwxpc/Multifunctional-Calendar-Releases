# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.1.1**（tag `v3.1.1`） |
| 发布日期 | 2026-12-23 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.1.1/Calendar.EXE) |
| 大小 | 67,919,782 字节 |
| SHA-256 | `46e9d115f1866fe18fdac455ebb2cb117031d8a294bf944df1e5fe5265f58489` |

## 本版本更新

- 修复 Win7 x64 从 3.0.9 升级后任务栏系统日历未被替换的问题（Win10/11 不受影响）
- 安装前先调用 clock-ctl.exe --stop 安全卸载旧时钟 hook，并清理 %APPDATA%\electron-calendar\hook.state 等陈旧注入状态，避免新主程序误判「已注入」而跳过
- 升级安装后自动重启 explorer.exe，释放旧 .old DLL 映射，确保新 ClockHook.dll 被重新注入并接管系统日历
- clock.ini 中保留用户时钟显示设置，[Launch] Cmd 指向新的 Calendar.exe
- 版本号升级至 3.1.1，覆盖范围与 3.1.0 一致，升级安装不会丢失已有日程与清单数据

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
