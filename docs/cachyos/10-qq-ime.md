# QQ 中文输入与启动配置持久化

- 经历时间：2026-10-23
- 环境：CachyOS / Hyprland / Wayland
- 状态：用户确认中文可用，持久配置已提供
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

QQ 可临时输入中文，但希望以后每次点击图标都生效。

## 排查与原因

一次终端命令只影响当次进程；应用菜单需要用户级 desktop 配置。

## 当时的处理

复制 /usr/share/applications/qq.desktop 到 ~/.local/share/applications/qq.desktop（已有文件先备份），保留原有图标等字段，将主入口改为：

```ini
Exec=env -u http_proxy -u https_proxy -u all_proxy -u HTTP_PROXY -u HTTPS_PROXY -u ALL_PROXY GTK_IM_MODULE=fcitx QT_IM_MODULE=fcitx XMODIFIERS=@im=fcitx /usr/bin/linuxqq --ozone-platform=x11 %U
```

## 结果与复查

历史用户明确表示 QQ 已能正常输入中文；之后提供了持久化方法。彻底退出后从菜单重开，直接执行 linuxqq 不会读取这个启动项。
