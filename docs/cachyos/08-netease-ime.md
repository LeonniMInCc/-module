# 网易云 GTK4 无法输入中文

- 经历时间：2026-11-05
- 环境：CachyOS / Hyprland / Wayland
- 状态：启动器已配置，实际输入待确认
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

网易云 GTK4 搜索框没有中文输入。

## 排查与原因

当时通过为 GTK 应用单独提供 Fcitx 输入模块处理。

## 当时的处理

用户启动器 ~/.local/share/applications/com.gitee.gmg137.NeteaseCloudMusicGtk4.desktop 的主入口为：

```ini
Exec=/usr/bin/env XMODIFIERS=@im=fcitx GTK_IM_MODULE=fcitx netease-cloud-music-gtk4
```

## 结果与复查

启动器已通过历史校验，整理时核对配置仍存在。完全退出托盘后台，再从应用菜单启动测试；终端直接运行程序不会自动使用 desktop 中的环境。
