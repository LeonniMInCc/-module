# 达尔优网页看到接收器但点击无反应

- 经历时间：2026-11-07
- 环境：CachyOS / Hyprland / Wayland
- 状态：用户确认已解决
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

Chromium 列出 EK75 接收器，点击仍无反应或提示设备不可用。

## 排查与原因

260d:0042 对应 hidraw 节点只有 root 可读写。网站列出设备名称不等于浏览器能向设备发送配置命令。

## 当时的处理

当时使用的规则和处理顺序：

```bash
echo 'SUBSYSTEM=="hidraw", KERNEL=="hidraw*", ATTRS{idVendor}=="260d", ATTRS{idProduct}=="0042", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/70-dareu-ek75.rules
sudo udevadm control --reload-rules
```

随后拔下并重新插入 USB 接收器，刷新网页并重新连接；只关闭键盘电源不会让接收器重新枚举。

## 结果与复查

用户明确反馈“现在可以了”。uaccess 向当前活跃本地桌面用户授权；规则按 VID/PID 匹配，同型号同 ID 接收器也会匹配。撤销可删除该规则并重载，再拔插接收器；不要把浏览器作为 root 运行。
