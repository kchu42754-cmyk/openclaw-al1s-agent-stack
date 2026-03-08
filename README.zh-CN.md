# OpenClaw AL-1S Agent Stack

这是一个偏“实战可用”的 `OpenClaw` 多渠道智能体集成方案，目标是把它变成一个真正能干活的聊天入口，而不是只会演示的 bot。

当前这套方案已经可以：

- 通过 `Telegram`、`Discord` 聊天
- 把编码任务路由到 `Codex`、`OpenCode`
- 用 `MiniMax` 做自然语言网页搜索和图片理解
- 通过更严格的路由与人格规则，减少主模型“乱猜”和“冒充工具结果”

## 这套方案包含什么

- 开启 `full / exec` 权限的 `OpenClaw`
- 使用 pairing 的 Telegram 私聊接入
- 已打通的 Discord 服务器聊天接入
- 已连接 `MiniMax Coding Plan` 的 OpenCode
- 已登录可用的 Codex
- 高执行力版本的 workspace 行为规则
- shared memory 与各 agent 独立 workspace
- 自然语言触发的：
  - 联网搜索
  - 图片理解
  - 编码执行器路由

## 核心设计思路

设计目标很简单：

- `OpenClaw` 负责统一聊天入口
- `OpenClaw` 负责保存主要规则和上下文连续性
- `Codex` 和 `OpenCode` 负责执行，不负责长期事实源
- `MiniMax` 通过自然语言搜索/看图方式提供能力

## 当前已可用能力

- Telegram bot 可用
- Discord bot 可用
- 自然语言联网搜索可用
- 自然语言图片理解可用
- 显式 Codex 路由可用
- 显式 OpenCode 路由可用

示例：

- `帮我查一下今天金价`
- `上网搜一下 OpenClaw 官网`
- `介绍一下这个图片`
- `必须用 Codex，总结这个项目怎么启动`

## 仓库结构

- `README.md`
  英文说明
- `README.zh-CN.md`
  中文说明
- `docs/remote-state.md`
  当前远端状态归档
- `docs/next-steps.md`
  后续建议事项

## 推荐仓库名

推荐使用：

- `openclaw-al1s-agent-stack`

理由：

- `openclaw`：平台名称明确
- `al1s`：对应当前实际部署的助手身份
- `agent-stack`：表示这不是单个 skill，而是一整套集成方案

## 当前已知说明

- 这次实测里，`MiniMax Coding Plan` 的 key 在 `https://api.minimaxi.com` 上可用
- 官方文档里出现过 `https://api.minimax.io`，但在这台机器上实测返回 `invalid api key`
- provenance 目前已经可用，但后面还可以继续统一和美化

## 下一步建议

1. 接入飞书 / Lark
2. 统一 provenance 文案
3. 把最可复用的部分拆成一个或多个 ClawHub skill
4. 推送到 GitHub
