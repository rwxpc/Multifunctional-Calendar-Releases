# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.0.9**（tag `v3.0.9`） |
| 发布日期 | 2026-12-21 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.0.9/Calendar.EXE) |
| 大小 | 67,748,903 字节 |
| SHA-256 | `37d24951fd2bceb1c007acd08cbb0c88bfebc34c72823712cfa6759a53747bad` |

## 本版本更新

- 更新程序图标为新版 Calendar.png（安装包图标、主程序图标、关于页 logo 同步更新）
- 版本号升级至 3.0.9，已安装 3.0.8 的用户现在可以通过「关于 → 检查更新」收到新版本提示
- 保留 3.0.8 的全部稳定性改进：语言包精简、休眠唤醒自愈、数据原子写入与损坏修复
- 升级安装不会丢失已有日程、清单与设置数据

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
