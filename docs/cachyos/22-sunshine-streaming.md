# Hyprland 串流捕获与旧显卡编码配置

- 经历时间：2026-10-23
- 环境：CachyOS / Hyprland / Wayland
- 状态：历史方案记录，未重新实测
- 记录依据：仓库 summary.txt 第一、四部分

## 遇到的问题

在 Hyprland / Wayland 上配置 Sunshine + Moonlight 远程串流，硬件为 GTX 960。

## 排查与原因

摘要记录使用 wlr 捕获、NVENC 编码及独立虚拟屏幕；旧显卡不能使用 AV1 编码。原文没有提供具体报错或协商日志。

## 当时的处理

原始配置片段：

```ini
encoder = nvenc
capture = wlr
output_name = HEADLESS-1
```

创建虚拟输出的历史命令：

```bash
hyprctl output create headless HEADLESS-1
```

通过 Tailscale 建立设备连接，再由 Moonlight 配对 Sunshine。

## 结果与复查

这是当时版本的配置记录；不能把 wlr 写成所有版本唯一可用的捕获方式，也不能将自动降级编码当成必然行为。需要用实际版本的捕获、编码日志核验；本次仅整理文档。
