# 锁定 Hyprland 后系统更新出现共享库依赖冲突

- 经历时间：2026-11-07
- 环境：CachyOS / Hyprland / Wayland
- 状态：未解决，保留当前桌面版本
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

执行 paru -Syu chromium 时，Hyprland 忽略升级，事务无法准备。

## 排查与原因

当时 Hyprland 0.56.2-4 被锁定，候选为 0.57.1-1.1。aquamarine 0.16.0-1.1 不再满足 libaquamarine.so=14-64，hyprgraphics 0.6.0-1.1 不再满足 libhyprgraphics.so=4-64。用户说明因显卡兼容问题不能升级桌面。

## 当时的处理

尊重用户保留旧版桌面的限制，没有执行同步升级 Hyprland，也没有跳过依赖检查。曾提出 Flatpak Chromium 作为候选，但没有实施；最终 Chromium 按前一篇所述装上。

## 结果与复查

桌面及配套库整体升级问题仍待处理。只锁 Hyprland 本体不能保证其共享库依赖可继续升级；不得将 Chromium 安装成功写成系统依赖冲突已修复。
