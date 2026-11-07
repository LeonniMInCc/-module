# Steam 无法使用拼音输入

- 经历时间：2026-11-04
- 环境：CachyOS / Hyprland / Wayland
- 状态：启动器已配置，实际输入待确认
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

Steam 搜索框无法输入中文。

## 排查与原因

当时 Steam 使用 XWayland，启动环境需要连接 Fcitx5 的 XIM。

## 当时的处理

在用户级 ~/.local/share/applications/steam.desktop 中，为主入口及相关动作的 Exec 加入环境：

```ini
Exec=/usr/bin/env XMODIFIERS=@im=fcitx GTK_IM_MODULE=xim /usr/bin/steam %U
```

其他动作保留各自原有 steam:// 参数。

## 结果与复查

历史记录启动器校验通过；整理时核对当前文件仍有这些环境设置。保存游戏后完全退出 Steam，再从应用菜单启动测试。旧进程不会因编辑启动器自动加载配置。
