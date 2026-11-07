# Fish 中找不到 Gem 安装的工具

- 经历时间：2026-10-23
- 环境：CachyOS / Hyprland / Wayland
- 状态：历史问题记录，原命令路径需复核
- 记录依据：仓库 summary.txt 第二、四部分

## 遇到的问题

安装 one_gadget、seccomp-tools 后，Fish 中找不到命令。

## 排查与原因

摘要指向用户 Gem 可执行目录未进入 PATH。原始软链接命令使用 Ruby 完整版本号拼路径，目录布局未必与此一致。

## 当时的处理

历史做法是在 /usr/local/bin 建立软链接；复查时应先定位真实目录：

```bash
ruby -r rubygems -e 'puts Gem.user_dir'
```

确认其 bin 目录确实包含工具后，可在 Fish 使用 fish_add_path 加入该目录，再用 command -v one_gadget 与 command -v seccomp-tools 检查。不要盲目复制原文的版本号拼接路径。

## 结果与复查

原始摘要没有软链接检查输出；本次未修改 shell PATH 或系统链接。Ruby 升级后路径可能变化，需要重新核对。
