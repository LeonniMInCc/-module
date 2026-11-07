# Steam 启动缓慢与系统 DNS 超时

- 经历时间：2026-11-03
- 环境：CachyOS / Hyprland / Wayland
- 状态：DNS 修复已验证，完整登录待确认
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

更新服务器轮流超时，每个约两分钟；登录也出现连接超时。

## 排查与原因

当时系统 DNS 的 UDP、TCP 查询均超时，替代 DNS 可以解析；FlClash 的本地代理可访问 Steam，但未开 TUN，不能据此认定所有 Steam 流量均走代理。

## 当时的处理

在 NetworkManager 当前有线连接中，将 IPv4 DNS 改为 223.5.5.5、119.29.29.29，保留原静态 IP 和网关。

```bash
nm-connection-editor
```

若为 DHCP，选择仅自动获取地址并手动设置 DNS；重新连接后生效。不要直接改由 NetworkManager 管理的 /etc/resolv.conf。

## 结果与复查

当时已验证域名解析成功，更新服务器直连 HTTP 200，耗时约 1.2 秒。聊天没有完整登录成功确认。公共 DNS 不能直接替代依赖内部域名的网络配置。
