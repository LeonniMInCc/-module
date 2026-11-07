# 工作区快捷键没有新增工作区

- 经历时间：2026-11-03 至 2026-11-04
- 环境：CachyOS / Hyprland / Wayland
- 状态：已配置并验证加载
- 记录依据：项目历史聊天（已省略原始日志、截图及个人网络信息）

## 遇到的问题

Super + Ctrl + ↓ 没有使工作区数量增加；早先给出的 dispatcher 命令报错。

## 排查与原因

该快捷键选择当前显示器已有的空工作区（emptym），不是每次生成新编号。当前项目使用 Lua 配置及 hl.dsp 接口。

## 当时的处理

当时执行成功的命令：

```bash
hyprctl dispatch 'hl.dsp.focus({ workspace = 4 })'
```

在 ~/.config/hypr/config/binds.lua 中已加入：

```lua
for i = 1, 10 do
    local key = tostring(i % 10)
    hl.bind(mainMod .. " + CONTROL + " .. key, hl.dsp.focus({ workspace = i }))
end
```

## 结果与复查

Super + Ctrl + 1–9 切换或创建对应工作区，0 对应 10。历史已确认十个绑定加载；整理时再次核对文件。空工作区离开后可能消失。该语法记录的是当时配置，不能直接套用所有 Hyprland 版本。
