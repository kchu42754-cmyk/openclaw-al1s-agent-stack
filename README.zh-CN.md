# OpenClaw AL-1S Agent Stack

一个偏实战、可自托管的 `OpenClaw` 智能体集成方案，用来把聊天机器人变成真正能干活的助手。

这个仓库记录的是一套已经跑通的方案：由 `OpenClaw` 作为统一对话入口，在背后接入 `Codex`、`OpenCode` 和 `MiniMax`，把聊天、编码执行、联网搜索、图片理解这些能力整合在一起。

[English](./README.md) | 简体中文

## 为什么做这个仓库

很多 agent 演示看起来很酷，但真正用起来常常有几个问题：

- 只会聊天，不会稳定执行
- 工具有没有真的跑，很难判断
- 路由不稳定，经常主模型自己猜
- 真实场景下不够顺手

这套方案想解决的是更实际的问题：

- 只和一个助手对话
- 让它根据任务自动选执行器
- 自然语言就能触发搜索和看图
- 减少“假装调用了工具”的情况
- 让系统适合日常持续使用

所以这不是一份普通的安装笔记，而是一套“更偏执行型”的 OpenClaw 工作流实践。

## 现在它能做什么

- 通过 Telegram 聊天
- 通过 Discord 聊天
- 把受限范围的编码任务交给 Codex
- 把常规编码/仓库任务交给 OpenCode
- 用 MiniMax 做自然语言联网搜索
- 用 MiniMax 做自然语言图片理解
- 通过更严格的 workspace 规则，减少工具幻觉和 provenance 混乱

示例：

- `帮我查一下今天金价`
- `上网搜一下 OpenClaw 官网`
- `介绍一下这个图片`
- `必须用 Codex，总结这个项目怎么启动`

## 整体结构

- `OpenClaw`
  主调度层，也是统一聊天入口
- `Telegram`
  私聊入口
- `Discord`
  频道入口
- `Codex`
  显式指定时使用的编码执行器
- `OpenCode`
  默认编码执行器
- `MiniMax`
  联网搜索和图片理解能力来源

## 设计原则

- 一个助手，多个后端执行器
- 优先自然语言，而不是背命令
- 执行器必须真跑，不允许“脑补”
- provenance 尽量可见
- workspace 行为规则和模型本身同样重要

## 当前状态

这套方案已经在真实使用里跑通：

- Telegram bot 可用
- Discord bot 可用
- 自然语言联网搜索可用
- 自然语言图片理解可用
- 显式 Codex 路由可用
- 显式 OpenCode 路由可用

当前实际部署里还包括：

- 开启 `full` / `exec` 的 OpenClaw
- 独立的 per-agent workspaces
- shared memory 目录
- 定制的路由规则
- 更严格的 executor 防幻觉约束

## 仓库内容

- [`README.md`](./README.md)
  英文首页
- [`README.zh-CN.md`](./README.zh-CN.md)
  中文首页
- [`docs/remote-state.md`](./docs/remote-state.md)
  当前远端部署快照
- [`docs/next-steps.md`](./docs/next-steps.md)
  适合继续推进的事项

## 部署中的实际说明

- 这次实测里，MiniMax Coding Plan 的 key 在 `https://api.minimaxi.com` 可用
- 同一把 key 在 `https://api.minimax.io` 上返回了 `invalid api key`
- provenance 现在已经基本可用，但后面还可以继续统一和美化

这个公开仓库已经去掉了具体部署中的敏感环境值。

## 下一步最值得做的事

1. 接入飞书 / Lark
2. 统一 provenance 文案
3. 把最可复用的部分拆成一个或多个 ClawHub skill
4. 继续补安装与配置示例

## 仓库命名

推荐仓库名：

- `openclaw-al1s-agent-stack`

这个名字比较准确地表达了三件事：

- `openclaw`：平台
- `al1s`：当前部署助手身份
- `agent-stack`：这是一整套集成方案，不是单个插件
