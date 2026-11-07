# ChatGPT Desktop 无法输入中文

- 经历时间：2026-10-23
- 环境：CachyOS / Hyprland / Wayland
- 状态：已提供启动器修改，实际输入待确认
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

QQ 已能输入中文，新安装的 ChatGPT Desktop 仍不能输入。

## 排查与原因

用户启动器当时强制原生 Wayland；历史采用 XWayland 和 Fcitx 模块测试，保留原有本地代理设置。

## 当时的处理

备份 ~/.local/share/applications/chatgpt.desktop，保留原代理与 NO_PROXY 环境，在 Exec 中加入 GTK_IM_MODULE=fcitx、QT_IM_MODULE=fcitx、XMODIFIERS=@im=fcitx，将应用参数改为 --ozone-platform=x11。

不含代理字段的结构示例：

```ini
Exec=env GTK_IM_MODULE=fcitx QT_IM_MODULE=fcitx XMODIFIERS=@im=fcitx chatgpt --ozone-platform=x11 %U
```

## 结果与复查

该条是历史客户端处理方案，不代表所有同名客户端都使用同一框架。完全退出包括托盘进程后从菜单启动测试；没有查到最终输入成功确认。
