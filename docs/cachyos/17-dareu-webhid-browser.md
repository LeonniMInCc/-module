# 达尔优 EK75 网页驱动在 Firefox 不可用

- 经历时间：2026-11-07
- 环境：CachyOS / Hyprland / Wayland
- 状态：已切换 Chromium，后续设备连接成功
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

ALL IN ONE 网页无法正常连接键盘；下载的 EK75 驱动也不确定能否在 Linux 运行。

## 排查与原因

历史检查 ZIP 只有 Windows 32 位程序 DAREU_ALL_IN_ONE.exe，不能原生运行。网页连接需要 WebHID，当时改用 Chromium。

## 当时的处理

访问 https://dr.dareu.com/ ，用 Chromium 连接并授权接收器。Windows 安装程序当时没有被执行；没有通过 Wine 验证硬件控制。

## 结果与复查

后来 Chromium 已能列出设备，但仍需修复 hidraw 权限，见下一篇。安装 Chromium 时还遇到 404 与系统依赖冲突，分开记录。
