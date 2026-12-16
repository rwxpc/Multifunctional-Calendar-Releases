# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.0.6**（tag `v3.0.6`） |
| 发布日期 | 2026-12-16 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.0.6/Calendar.EXE) |
| 大小 | 72,129,994 字节 |
| SHA-256 | `acd6aa58829fb68def0c53b71e73547c1ade60d1b98aa70ccfd5a7a3f61b1e9a` |

## 本版本更新

- 仓库拆分：源码仓 rwxpc/Multifunctional-Calendar 转为私有，新增公开发布仓 rwxpc/Multifunctional-Calendar-Releases，版本信息与 exe 只从发布仓对外分发
- 「关于 → 检查更新」改为读取发布仓 main 分支 version.json（首选通道），失败时回退发布仓 Releases API，下载地址限定为发布仓域名
- 版本比较改为逐段数值比较（如 3.0.10 > 3.0.9），远端版本不高于本机时显示「已是最新版」，不再因版本号不一致误报「有新版本」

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
