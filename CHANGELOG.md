# 更新日志

多功能日历各版本更新记录（新版本在最上方）。

## v3.0.6（2026-12-16）

- 仓库拆分：源码仓 rwxpc/Multifunctional-Calendar 转为私有，新增公开发布仓 rwxpc/Multifunctional-Calendar-Releases，版本信息与 exe 只从发布仓对外分发
- 「关于 → 检查更新」改为读取发布仓 main 分支 version.json（首选通道），失败时回退发布仓 Releases API，下载地址限定为发布仓域名
- 版本比较改为逐段数值比较（如 3.0.10 > 3.0.9），远端版本不高于本机时显示「已是最新版」，不再因版本号不一致误报「有新版本」

