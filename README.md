# 多功能日历 · 公开发布仓

本仓库是「多功能日历」的**对外发布仓**，只存放版本信息与安装包；源码仓为私有，不对外公开。

## 最新版本

| 项目 | 内容 |
| --- | --- |
| 版本号 | **3.0.7**（tag `v3.0.7`） |
| 发布日期 | 2026-12-16 |
| 安装包 | [Calendar.EXE](https://github.com/rwxpc/Multifunctional-Calendar-Releases/releases/download/v3.0.7/Calendar.EXE) |
| 大小 | 72,142,113 字节 |
| SHA-256 | `1bbc89dfdfb542adfa31adb1db89ab9cbfdd67247d9301d6dc1f090c910bd97d` |

## 本版本更新

- 修复升级安装中途报错「不能打开要写入的文件 …ClockHook11.dll」：该 DLL 被任务栏时钟 hook 注入 explorer.exe 长期加载，安装器直接覆盖会失败；现安装前先连同子进程结束旧程序，并把被占用的 hook DLL 与主程序改名让位后再写入新文件，旧文件重启后由系统自动清理
- 结束旧进程改为 taskkill /F /T（连同子进程）
- 卸载程序同步加固：先通知时钟 hook 停止，被 explorer 占用的残余文件通过「重启后删除」清理，避免卸载残留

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
