# Hermes Agent Configuration

Configuration backup for [Hermes Agent](https://github.com/NousResearch/hermes-agent) personal AI assistant.

## Quick Setup

### 1. Install Hermes Agent

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash --skip-setup
```

### 2. Copy config files

```bash
# Copy config (edit API keys first!)
cp hermes/config.yaml ~/.hermes/config.yaml

# Copy persona
cp hermes/SOUL.md ~/.hermes/SOUL.md

# Copy env template and fill in secrets
cp hermes/.env.example ~/.hermes/.env
```

### 3. Set API keys in `~/.hermes/config.yaml`

Replace these placeholders with your actual keys:

| Placeholder | Where to get |
|---|---|
| `YOUR_TENSORMESH_API_KEY` | [TensorMesh](https://serverless.tensormesh.ai) |
| `YOUR_BLUESMINDS_API_KEY` | [BluesMinds](https://api.bluesminds.com) |
| `YOUR_BANKOFAI_API_KEY` | [BankOfAI](https://api.bankofai.io) |

### 4. Set Telegram bot token in `~/.hermes/.env`

```
TELEGRAM_BOT_TOKEN=your_token_from_botfather
TELEGRAM_ALLOWED_USERS=your_telegram_user_id
```

### 5. Start

```bash
source ~/.bashrc

# Interactive chat
hermes

# Start Telegram bot
hermes gateway run
```

## Files

| File | Description |
|---|---|
| `config.yaml` | Main Hermes config (model, personality, fallbacks, etc.) |
| `SOUL.md` | Persona, tone, boundaries, language rules |
| `.env.example` | Environment template (API keys, bot tokens) |

## Stack

- **Primary model:** `Qwen/Qwen3.5-397B-A17B-FP8` via TensorMesh
- **Fallback 1:** `minimax-m2` via BluesMinds
- **Fallback 2:** `claude-opus-4.8` via BankOfAI
- **Personality:** `avoid-ai-writing` (anti AI slop)
- **Telegram bot:** `@babuWEB3_bot`
- **Language:** Auto-detect (Indonesian casual lo/gue, English professional-casual)
