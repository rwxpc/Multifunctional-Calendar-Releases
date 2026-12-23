# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.1.3**（tag `v3.1.3`） |
| 发布日期 | 2026-12-23 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.1.3/Calendar.EXE) |
| 大小 | 67,928,013 字节 |
| SHA-256 | `11cc09831e07688f166707feea52b5cb9fe85ae1b80940b392f318fad54846d3` |

## 本版本更新

- 修复 Windows 7 升级安装后任务栏系统日历未被替换的问题，同时保持 Windows 10/11 不黑屏
- 安装器按系统版本分支：仅 Windows 7（CurrentVersion=6.1）且此前安装过任务栏 hook 时，在复制完成后结束 explorer.exe 以释放旧 ClockHook.dll 映射，并依赖 Winlogon 以用户原完整性自动重启，不主动提权拉起
- Windows 10/11 继续使用 ClockHook11.dll XAML hook 与 --stop 安全卸载，不重启 explorer，避免桌面黑屏
- 保留 clock-ctl.exe --stop 与 %APPDATA%\electron-calendar\hook.state 陈旧状态清理，升级安装不丢失日程、提醒与桌面事项清单数据
- 若 Win7 系统被禁用了 AutoRestartShell，安装后请手动重启 explorer.exe 或注销重新登录一次以完成任务栏日历替换
- 版本号升级至 3.1.3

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
