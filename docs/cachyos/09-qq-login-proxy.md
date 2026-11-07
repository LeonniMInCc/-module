# QQ 一直停留在登录中

- 经历时间：2026-10-23
- 环境：CachyOS / Hyprland / Wayland
- 状态：用户确认恢复登录，原因存在不确定性
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

QQ 长时间停留在登录中。

## 排查与原因

清除启动时继承的代理变量后恢复，说明代理环境很可能有关；当时也执行过退出重启，不能完全排除重启的作用。

## 当时的处理

启动 QQ 时只清除该进程的代理环境：

```bash
env -u http_proxy -u https_proxy -u all_proxy -u HTTP_PROXY -u HTTPS_PROXY -u ALL_PROXY /usr/bin/linuxqq --ozone-platform=x11
```

## 结果与复查

用户表示“现在好了”。这次处理没有要求关闭整个系统代理；输入法是另一个问题，见下一篇。
