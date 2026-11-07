# Python 3.14 与 Pwn 工具依赖兼容

- 经历时间：2026-10-23
- 环境：CachyOS / Hyprland / Wayland
- 状态：历史处理原则，缺少具体失败版本
- 记录依据：仓库 summary.txt 第二、四部分

## 遇到的问题

滚动发行系统升级 Python 后，旧版 Pwn 工具可能不兼容；原始摘要未记录具体 traceback。

## 排查与原因

系统 Python 与 pip 安装的依赖版本可能不一致，不能从摘要推断唯一根因。

## 当时的处理

摘要采用发行版软件包管理工具链：

```bash
sudo pacman -S gdb python-pwntools patchelf binutils ruby rubygems
```

原文还记录 pwndbg-git 与 gdbinit 配置，但具体 source 路径需要按实际安装结果检查。

## 结果与复查

保留当时的选型经验，不沿用“官方源是唯一方法”的绝对表述。没有对应工具版本与错误日志，不能将 Python 3.14 本身判定为全部问题的原因。
