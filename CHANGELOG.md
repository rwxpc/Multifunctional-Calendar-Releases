# 更新日志

多功能日历各版本更新记录（新版本在最上方）。

## v3.1.7（2026-12-25）

- 新增任务栏时钟 hook 自愈看门狗（clock-watchdog.cjs，由 boot.cjs 注入），解决 Windows 7 重启后「日历替换约 1 秒即失效、程序仍在后台」的问题
- 看门狗周期读取 %APPDATA%\electron-calendar\hook.state，发现 hooked=0 / 状态缺失时按 3s→6s→12s→24s→48s→60s 退避重新调用 clock-ctl.exe --ensure，健康时 30 秒复查，直到 hook 恢复为 hooked=1
- 看门狗监听 before-quit / will-quit，程序退出时立即停止，不干扰关机与任务栏 hook 安全卸载
- 看门狗只读 hook.state 与调用 --ensure，不结束进程、不改注册表、不动 schedule/日志/提醒逻辑
- 保持 3.1.6 的 Win7 覆盖安装修复（AutoRestartShell=1 才重启 explorer、禁止提权拉起高权限 shell、回滚强制退出）
- 保持 3.1.6 的桌面恢复与点击系统时间弹出本程序日历行为，升级安装不丢失已有日程、提醒与桌面事项清单数据
- 版本号升级至 3.1.7

## v3.1.6（2026-12-24）

- 修复 Windows 7 覆盖安装后桌面图标与壁纸无法恢复的问题，桌面正常显示、点击系统时间可正常弹出本程序日历
- 修正 AutoRestartShell 判断：注册表值缺失（空串）时不再误判为"已禁用"，必须显式等于 1 才允许结束 explorer.exe 释放旧 ClockHook.dll 映射
- 删除 3.1.5 的 PowerShell 提权兜底重启 explorer 逻辑，避免拉起高完整性 shell 造成桌面黑屏
- 回退 3.1.4 的强制 app.exit(0) 负优化，保持任务栏 hook 安全卸载与程序退出清理流程完整
- 保留 3.1.3 的 clock-ctl.exe --stop 安全 detach、hook.state 陈旧状态清理，以及仅 Windows 7 且此前安装过 hook 时才重启 explorer 的分支逻辑
- 升级安装不丢失已有日程、提醒记录与桌面事项清单数据，Windows 10/11 不重启 explorer
- 版本号升级至 3.1.6

## v3.1.3（2026-12-23）

- 修复 Windows 7 升级安装后任务栏系统日历未被替换的问题，同时保持 Windows 10/11 不黑屏
- 安装器按系统版本分支：仅 Windows 7（CurrentVersion=6.1）且此前安装过任务栏 hook 时，在复制完成后结束 explorer.exe 以释放旧 ClockHook.dll 映射，并依赖 Winlogon 以用户原完整性自动重启，不主动提权拉起
- Windows 10/11 继续使用 ClockHook11.dll XAML hook 与 --stop 安全卸载，不重启 explorer，避免桌面黑屏
- 保留 clock-ctl.exe --stop 与 %APPDATA%\electron-calendar\hook.state 陈旧状态清理，升级安装不丢失日程、提醒与桌面事项清单数据
- 若 Win7 系统被禁用了 AutoRestartShell，安装后请手动重启 explorer.exe 或注销重新登录一次以完成任务栏日历替换
- 版本号升级至 3.1.3

## v3.1.2（2026-12-23）

- 修复 3.1.1 在 Windows 10/11 升级安装后桌面黑屏的问题（保留 Win7 系统日历替换修复）
- 移除安装段结束并重启 explorer.exe 的逻辑：旧 hook 已由 clock-ctl.exe --stop 内部 ClockHookDetach/ClockHookStop 安全卸载，无需中断桌面 shell，避免提权安装器拉起高完整性 explorer 造成黑屏
- 保留 clock-ctl.exe --stop 与 %APPDATA%\electron-calendar\hook.state 陈旧状态清理，Win7 升级后仍能重新注入并替换系统日历
- 旧 .old 文件改由 Delete /REBOOTOK 登记，下次系统重启自动清除，不影响本次安装与使用
- 版本号升级至 3.1.2，原有日程、提醒与桌面事项清单数据不受影响

## v3.1.1（2026-12-23）

- 修复 Win7 x64 从 3.0.9 升级后任务栏系统日历未被替换的问题（Win10/11 不受影响）
- 安装前先调用 clock-ctl.exe --stop 安全卸载旧时钟 hook，并清理 %APPDATA%\electron-calendar\hook.state 等陈旧注入状态，避免新主程序误判「已注入」而跳过
- 升级安装后自动重启 explorer.exe，释放旧 .old DLL 映射，确保新 ClockHook.dll 被重新注入并接管系统日历
- clock.ini 中保留用户时钟显示设置，[Launch] Cmd 指向新的 Calendar.exe
- 版本号升级至 3.1.1，覆盖范围与 3.1.0 一致，升级安装不会丢失已有日程与清单数据

## v3.1.0（2026-12-23）

- 内存占用优化：将 GPU 并入主进程（--in-process-gpu），消除独立 GPU 进程常驻开销，并规避 GPU 沙箱异常
- 内存占用优化：AudioService 内联到主进程，减少一个常驻辅助进程
- 内存占用优化：精简 Chromium 后台组件（崩溃上报、后台网络、组件更新、默认应用、扩展、同步、首次运行）
- 仅调整本程序自带的 Chromium 运行时开关，不依赖系统 Chrome/Chromium，提醒声音与天气联网功能不受影响
- 安装后主程序与卸载程序分别命名为 Calendar.exe 与 UnCalendar.exe，桌面快捷方式「多功能日历」指向 Calendar.exe
- 修复安装器自终止问题：安装包与安装后主程序同名时，不再用 taskkill /IM 误杀安装器自身，改为按目标路径精确结束旧进程
- 开机自动运行选项改用 NSIS 原生组件页，默认勾选、可取消，兼容交互式与静默安装
- 版本号升级至 3.1.0，覆盖范围与 3.0.9 一致，升级安装不会丢失已有日程与清单数据

## v3.0.9（2026-12-21）

- 更新程序图标为新版 Calendar.png（安装包图标、主程序图标、关于页 logo 同步更新）
- 版本号升级至 3.0.9，已安装 3.0.8 的用户现在可以通过「关于 → 检查更新」收到新版本提示
- 保留 3.0.8 的全部稳定性改进：语言包精简、休眠唤醒自愈、数据原子写入与损坏修复
- 升级安装不会丢失已有日程、清单与设置数据

## v3.0.8（2026-12-21）

- 更新程序图标为新版 Calendar.png（含安装图标、主程序图标、关于页 logo），功能与版本号不变（3.0.8）

## v3.0.7（2026-12-16）

- 修复升级安装中途报错「不能打开要写入的文件 …ClockHook11.dll」：该 DLL 被任务栏时钟 hook 注入 explorer.exe 长期加载，安装器直接覆盖会失败；现安装前先连同子进程结束旧程序，并把被占用的 hook DLL 与主程序改名让位后再写入新文件，旧文件重启后由系统自动清理
- 结束旧进程改为 taskkill /F /T（连同子进程）
- 卸载程序同步加固：先通知时钟 hook 停止，被 explorer 占用的残余文件通过「重启后删除」清理，避免卸载残留

## v3.0.6（2026-12-16）

- 仓库拆分：源码仓 rwxpc/Multifunctional-Calendar 转为私有，新增公开发布仓 rwxpc/Multifunctional-Calendar-Releases，版本信息与 exe 只从发布仓对外分发
- 「关于 → 检查更新」改为读取发布仓 main 分支 version.json（首选通道），失败时回退发布仓 Releases API，下载地址限定为发布仓域名
- 版本比较改为逐段数值比较（如 3.0.10 > 3.0.9），远端版本不高于本机时显示「已是最新版」，不再因版本号不一致误报「有新版本」

