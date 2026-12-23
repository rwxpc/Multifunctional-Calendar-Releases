# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.1.2**（tag `v3.1.2`） |
| 发布日期 | 2026-12-23 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.1.2/Calendar.EXE) |
| 大小 | 67,922,330 字节 |
| SHA-256 | `ca666b14036859615a152a0ac1c9ade97c49b54bdd7ae1a404ff8393204615dc` |

## 本版本更新

- 修复 3.1.1 在 Windows 10/11 升级安装后桌面黑屏的问题（保留 Win7 系统日历替换修复）
- 移除安装段结束并重启 explorer.exe 的逻辑：旧 hook 已由 clock-ctl.exe --stop 内部 ClockHookDetach/ClockHookStop 安全卸载，无需中断桌面 shell，避免提权安装器拉起高完整性 explorer 造成黑屏
- 保留 clock-ctl.exe --stop 与 %APPDATA%\electron-calendar\hook.state 陈旧状态清理，Win7 升级后仍能重新注入并替换系统日历
- 旧 .old 文件改由 Delete /REBOOTOK 登记，下次系统重启自动清除，不影响本次安装与使用
- 版本号升级至 3.1.2，原有日程、提醒与桌面事项清单数据不受影响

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
