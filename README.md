# ModelGo Client Configs

One-line setup scripts to connect AI coding clients (pi, Claude Code, Cursor, …) to the ModelGo unified model API.

让 AI coding 客户端（pi、Claude Code、Cursor 等）一键接入 ModelGo 统一模型 API。

## Quick Start · 快速开始

### pi

```bash
# 中国大陆 / 需要 CDN 加速
curl -fsSL https://cdn.jsdelivr.net/gh/modelgo/clients@main/pi/install.sh | bash

# 其他地区
curl -fsSL https://raw.githubusercontent.com/modelgo/clients/main/pi/install.sh | bash
```

非交互式传 key（CI / 脚本场景）:

```bash
curl -fsSL https://cdn.jsdelivr.net/gh/modelgo/clients@main/pi/install.sh | bash -s -- mgk_xxx
```

### Claude Code / Cursor

Coming soon · 规划中

## What it does · 做了什么

| Item | Behavior |
|------|----------|
| API key | Prompted interactively, stored in macOS Keychain (or `~/.zshrc` on Linux); never written into the config file |
| Models | 63 models via `openai-completions` (gpt / deepseek / qwen / glm / kimi / minimax / doubao / gemini) + 10 Claude models via native `anthropic-messages` |
| Protocol | OpenAI Chat Completions passthrough + Anthropic Messages native |
| Existing config | Backed up to `models.json.bak` before overwrite |

## Security · 安全说明

- 脚本不含任何 API key；key 由每个人执行时交互输入，存入本机钥匙串
- macOS 用 `security` 钥匙串存储；Linux 降级为 shell 环境变量
- 配置模板中的模型清单与 `GET /v1/models` 公开一致，无敏感信息

## Layout · 目录

```
clients/
├── pi/install.sh        # pi 一键接入
├── claude-code/         # 预留
└── cursor/              # 预留
```
