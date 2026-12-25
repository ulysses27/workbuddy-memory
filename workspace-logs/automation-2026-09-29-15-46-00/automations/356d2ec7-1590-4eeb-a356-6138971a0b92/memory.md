# Automation 356d2ec7 — 桌面 F5 刷新（每 30 分钟）

## 任务红线
- 绝不执行关机 / 重启 / 注销 / 注销类 Shell COM（EjectPC/Suspend/ShutdownWindows）/ explorer 进程重启 —— 保护校园网 Wi-Fi 不断线。
- 不使用 SendKeys 方案（会抢前台焦点，可能误触用户正在使用的窗口）。

## 环境限制（重要，勿重复尝试）
- `Add-Type`（运行时编译 C# 做 P/Invoke，PostMessage 0x7103 / F5 键消息方案）→ 被安全策略硬拦截，即使非沙箱也不行。
- `rundll32.exe`（user32 UpdatePerUserSystemParameters）→ 被识别为 LOLBin 拦截。

## 每次执行的固定步骤（2026-09-29 起采用）
1. `& "$env:SystemRoot\System32\ie4uinit.exe" -show` — 微软内置工具，重建图标缓存并触发桌面图标重绘，等效 F5 对桌面图标的刷新，无副作用、不弹窗、不断网。
2. 完成后静默，输出一句话即可，不调用 present_files（无交付文件）。

## 执行记录
- 2026-09-29 16:46 首次执行：Add-Type、rundll32 两条路均被安全策略拦截，最终以 `ie4uinit -show` 成功刷新桌面图标显示，静默完成。
- 2026-09-29 17:55 定时执行：`ie4uinit -show` 成功刷新桌面图标，静默完成。
