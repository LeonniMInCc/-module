# Spotify 修改启动器后仍不能输入中文

- 经历时间：2026-11-05
- 环境：CachyOS / Hyprland / Wayland
- 状态：已确认 Wayland 启动，实际输入待确认
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

先给启动器加入输入法变量，用户仍反馈无法使用拼音。

## 排查与原因

Fcitx5 及模块检查正常；Spotify 仍运行在 XWayland。编辑启动器后旧进程仍存活，重新点击图标复用了旧进程。

## 当时的处理

最终在 ~/.config/spotify-flags.conf 中保存：

```text
--ozone-platform=wayland
--enable-wayland-ime
--wayland-text-input-version=3
```

用户启动器当前主入口：

```ini
Exec=/usr/bin/env -u GTK_IM_MODULE XMODIFIERS=@im=fcitx spotify --uri=%u
```

完全退出旧主进程，再重新打开。

## 结果与复查

历史已确认新窗口使用原生 Wayland、参数已加载；整理时文件仍保留这些设置。拼音输入需在搜索框按 Ctrl + 空格测试，历史未见最终用户确认。
