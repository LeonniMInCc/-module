# Hermes Desktop 无法输入中文

- 经历时间：2026-11-03
- 环境：CachyOS / Hyprland / Wayland
- 状态：配置完成，实际输入待确认
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

Fcitx5 存在，但 Hermes Desktop 输入框无法使用拼音。

## 排查与原因

当时按原生 Wayland 应用的输入协议路径处理，需要让客户端启用相应支持。

## 当时的处理

备份 ~/.hermes/config.yaml 后加入：

```yaml
desktop:
  electron_flags:
    - --ozone-platform=wayland
    - --enable-wayland-ime
    - --wayland-text-input-version=3
```

这里只展示相关字段，编辑时合并已有 desktop 配置，不覆盖整个文件。

## 结果与复查

整理时仍能在本机配置找到这三个参数。彻底退出并重启后，在输入框按 Ctrl + 空格并输入 nihao；历史中未见用户确认实际输入成功。
