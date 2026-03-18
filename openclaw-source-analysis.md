# OpenClaw 源码深度分析

## Context

用户正在使用 OpenClaw，需要对其源码有全面的理解，以便后续遇到任何使用问题时都能基于源码给出准确的回答。本文档是对 https://github.com/openclaw/openclaw 仓库的完整分析。

---

## 1. 项目概述

**OpenClaw** 是一个开源、多渠道的个人 AI 助手平台，设计为在用户自有设备上运行。核心理念是 **local-first**（本地优先），通过自托管的 Gateway 控制面板连接 20+ 消息平台，统一管理 AI 对话。

- **语言**: TypeScript (主体)、Swift (macOS/iOS)、Kotlin (Android)
- **运行时**: Node.js 22.12+
- **包管理器**: pnpm
- **构建工具**: tsdown (打包)、tsx (运行)、vitest (测试)

---

## 2. 项目结构

```
openclaw/
├── src/                    # 核心源码 (TypeScript)
│   ├── entry.ts            # 主引导文件
│   ├── cli/run-main.ts     # CLI 命令调度器 (Commander.js)
│   ├── gateway/            # Gateway WebSocket 控制面板
│   │   ├── server.impl.ts  # 主实现
│   │   ├── server-chat.ts  # AI 对话处理
│   │   ├── server-channels.ts  # 渠道管理
│   │   ├── server-cron.ts  # 定时任务
│   │   └── server-plugins.ts   # 插件加载
│   ├── channels/           # 渠道插件基础设施
│   ├── providers/          # AI 模型提供者
│   ├── routing/            # 消息路由
│   │   └── resolve-route.ts  # 路由解析核心
│   ├── config/             # 配置系统
│   ├── memory/             # 记忆系统
│   ├── plugins/            # 插件架构
│   ├── sessions/           # 会话管理
│   ├── auto-reply/         # 自动回复系统
│   ├── media/              # 媒体处理
│   ├── agents/             # Agent 运行时
│   ├── browser/            # 浏览器自动化
│   ├── canvas-host/        # Canvas 可视化工作区
│   ├── security/           # 安全与认证
│   ├── hooks/              # 事件钩子系统
│   ├── daemon/             # 守护进程
│   ├── tui/                # 终端 UI
│   └── web-search/         # 网络搜索集成
├── extensions/             # 75+ 渠道/提供者插件
│   ├── discord/
│   ├── telegram/
│   ├── slack/
│   ├── whatsapp/
│   ├── signal/
│   ├── imessage/
│   ├── anthropic/
│   ├── openai/
│   ├── google/
│   └── ...
├── apps/                   # 原生应用
│   ├── macos/
│   ├── ios/
│   ├── android/
│   └── shared/
├── skills/                 # 40+ 内置技能
├── docs/                   # 文档
└── test/                   # 测试
```

---

## 3. 核心消息流 (End-to-End)

```
[用户发消息]
    ↓
[1. 渠道接收] Telegram/Discord/Slack 等 API
    ↓ extensions/{channel}/inbound.ts
[2. 消息标准化] 统一格式 (sender, content, attachments, peer)
    ↓ gateway/server.impl.ts
[3. 路由解析] routing/resolve-route.ts
    ↓ 根据 peer/guild/role/account 匹配 agent + 生成 session key
[4. 会话加载] sessions/ + memory/
    ↓ 加载历史上下文和记忆
[5. AI 处理] gateway/server-chat.ts
    ↓ 构建 prompt → 调用 provider → 流式响应
[6. 响应发送] extensions/{channel}/outbound-adapter.ts
    ↓ 格式化 → 发送到平台 API
[7. 持久化] memory/manager.ts
    → 嵌入向量 → 存储到 sqlite-vec
```

### 路由解析优先级
1. Peer 级绑定 (特定用户 DM → 指定 agent)
2. 父级 peer (线程继承父级路由)
3. Discord 角色路由 (guild + memberRoleIds)
4. Guild/Team 级绑定
5. Account 级绑定
6. Channel 级绑定
7. 默认 agent

### Session Key 格式
```
"{agentId}:{channel}:{account}:peer:{peerId}"
"{agentId}:{channel}:{account}:guild:{guildId}:user:{userId}"
```

---

## 4. 配置系统

### 配置文件
- 主配置: `~/.openclaw/openclaw.json` (JSON5)
- 环境变量: `~/.openclaw/.env` 或 `./.env`

### 环境变量优先级
1. 进程环境变量 (最高)
2. `./.env` (项目根目录)
3. `~/.openclaw/.env`
4. `openclaw.json` 的 `env` 块 (最低)

### 配置结构
```json5
{
  gateway: {
    port: 18789,
    auth: { token: "...", password: "..." },
    tailscale: { bind: "..." }
  },
  channels: {
    telegram: {
      accounts: { default: { token: "BOT_TOKEN" } },
      dmPolicy: "pairing",  // pairing | allowlist | open | disabled
      groups: { "*": { requireMention: true } }
    },
    discord: { enabled: true, ... },
    slack: { ... }
  },
  agents: {
    defaults: {
      model: "anthropic/claude-opus-4-6",
      systemPrompt: "...",
      memory: { contextWindow: 100000 }
    },
    myagent: {
      routing: {
        bindings: [{ account: "...", targets: ["..."] }]
      }
    }
  },
  tools: { allowlist: [...] },
  memory: { mode: "hybrid", ... },
  plugins: { ... }
}
```

### 关键环境变量
```bash
OPENCLAW_GATEWAY_TOKEN=...
OPENCLAW_STATE_DIR=~/.openclaw
OPENCLAW_CONFIG_PATH=...
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GEMINI_API_KEY=...
TELEGRAM_BOT_TOKEN=...
DISCORD_BOT_TOKEN=...
SLACK_BOT_TOKEN=xoxb-...
```

---

## 5. 渠道插件架构

每个渠道的标准结构:
```
extensions/{channel}/
├── channel.ts           # ChannelPlugin 主实现
├── runtime.ts           # 运行时初始化
├── inbound.ts           # 接收消息
├── outbound-adapter.ts  # 发送响应
├── monitor.ts           # 状态监控
├── accounts.ts          # 多账号管理
└── send.ts              # API 调用
```

### 支持 20+ 渠道
WhatsApp, Telegram, Slack, Discord, Google Chat, Signal, iMessage,
IRC, Microsoft Teams, Matrix, 飞书, LINE, Mattermost, Twitch 等

### DM 安全策略
- **pairing**: 需配对码验证 (默认)
- **allowlist**: 仅白名单
- **open**: 对所有人开放
- **disabled**: 禁用 DM

---

## 6. AI 提供者

支持: Anthropic, OpenAI, Google Gemini, OpenRouter, Ollama, GitHub Copilot, Qwen 等

嵌入模型: OpenAI, Gemini, Voyage, Mistral, Ollama

---

## 7. 记忆系统

- 混合搜索 (语义 + 关键词)
- 向量数据库: sqlite-vec
- 会话级 + 全局记忆
- 时间衰减
- 查询扩展

---

## 8. Gateway WebSocket API

端口: **18789** (默认 127.0.0.1)

核心方法: connect, send, agent, health, status, presence, reload

---

## 9. 常用命令

```bash
openclaw gateway --port 18789 --verbose  # 启动
openclaw health                          # 健康检查
openclaw doctor                          # 全面诊断
openclaw config get                      # 查看配置
openclaw sessions list                   # 会话列表
openclaw logs                            # 日志
openclaw pairing approve <channel> <code>  # 配对审批
```

---

## 10. 常见问题排查

| 问题 | 检查位置 | 解决方向 |
|------|---------|---------|
| 渠道收不到消息 | enabled/token 配置 | server-channels.ts 日志 |
| 路由到错误 agent | routing bindings | resolve-route.ts debug |
| 记忆搜索无结果 | 嵌入模型配置 | search-manager.ts |
| 模型调用失败 | API key | provider 错误日志 |
| 发送失败 | 渠道权限/速率限制 | outbound-adapter 日志 |
| Gateway 启动失败 | 端口/Node.js 版本 | entry.ts 检查 |
