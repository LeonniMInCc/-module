# 利民 Phantom Spirit 120 Vision EVO 屏幕控制

- 经历时间：2026-10-31
- 环境：CachyOS / Hyprland / Wayland
- 状态：用户确认 GUI 已启动
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

想在 CachyOS 控制利民散热器上的屏幕，不清楚是否有可用驱动。

## 排查与原因

历史查询选择第三方 TRCC Linux；设备记录为 480×480，USB ID 87ad:70db。屏幕内容控制与主板风扇转速控制是不同功能。

## 当时的处理

当时提供的安装步骤：

```bash
curl -fLO https://github.com/Lexonight1/thermalright-trcc-linux/releases/latest/download/trcc-linux-latest-any.pkg.tar.zst
sudo pacman -U ./trcc-linux-latest-any.pkg.tar.zst
trcc gui
```

这是当时使用的下载入口，latest 资产可能变化。项目地址：https://github.com/Lexonight1/thermalright-trcc-linux

## 结果与复查

用户随后表示已经启动。可在界面选择设备、主题、亮度和旋转，媒体播放器用于视频/GIF。记录没有证明所有功能均已实测。
