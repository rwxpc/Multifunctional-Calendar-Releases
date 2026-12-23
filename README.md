# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.1.0**（tag `v3.1.0`） |
| 发布日期 | 2026-12-23 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.1.0/Calendar.EXE) |
| 大小 | 67,757,502 字节 |
| SHA-256 | `e1c9a5bfa19b76ace34da578daea0f6e8cea65e5c0ac561aea55e7ca7bf3fc36` |

## 本版本更新

- 内存占用优化：将 GPU 并入主进程（--in-process-gpu），消除独立 GPU 进程常驻开销，并规避 GPU 沙箱异常
- 内存占用优化：AudioService 内联到主进程，减少一个常驻辅助进程
- 内存占用优化：精简 Chromium 后台组件（崩溃上报、后台网络、组件更新、默认应用、扩展、同步、首次运行）
- 仅调整本程序自带的 Chromium 运行时开关，不依赖系统 Chrome/Chromium，提醒声音与天气联网功能不受影响
- 版本号升级至 3.1.0，覆盖范围与 3.0.9 一致，升级安装不会丢失已有日程与清单数据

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
