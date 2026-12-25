# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.1.7**（tag `v3.1.7`） |
| 发布日期 | 2026-12-25 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.1.7/Calendar.EXE) |
| 大小 | 67,921,138 字节 |
| SHA-256 | `c67b13764dd09c45c2b855c73d42e91b01ade9e41c3ed22079f282d5791f4001` |

## 本版本更新

- 新增任务栏时钟 hook 自愈看门狗（clock-watchdog.cjs，由 boot.cjs 注入），解决 Windows 7 重启后「日历替换约 1 秒即失效、程序仍在后台」的问题
- 看门狗周期读取 %APPDATA%\electron-calendar\hook.state，发现 hooked=0 / 状态缺失时按 3s→6s→12s→24s→48s→60s 退避重新调用 clock-ctl.exe --ensure，健康时 30 秒复查，直到 hook 恢复为 hooked=1
- 看门狗监听 before-quit / will-quit，程序退出时立即停止，不干扰关机与任务栏 hook 安全卸载
- 看门狗只读 hook.state 与调用 --ensure，不结束进程、不改注册表、不动 schedule/日志/提醒逻辑
- 保持 3.1.6 的 Win7 覆盖安装修复（AutoRestartShell=1 才重启 explorer、禁止提权拉起高权限 shell、回滚强制退出）
- 保持 3.1.6 的桌面恢复与点击系统时间弹出本程序日历行为，升级安装不丢失已有日程、提醒与桌面事项清单数据
- 版本号升级至 3.1.7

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
