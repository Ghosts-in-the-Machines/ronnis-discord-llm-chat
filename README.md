# Ronni's Discord LLM Chat

A simple bridge that lets you talk to OpenAI-compatible or Anthropic Claude LLMs through your Discord channels.

## 🚀 Quick Start

### TODO: discord bot guide in developer portal!!! perms need to be right

### Option 1: Simple Setup (No Docker)
1. **Prepare Environment**: Copy `.env.example` to a new file named `.env`.
2. **Configure**: Open `.env` and fill in your `DISCORD_BOT_TOKEN`, `API_BASE_URL`, `API_KEY`, and `MODEL`.
3. **Launch**: Run the startup script for your system:
   - **Linux/Mac**: `./run.sh`
   - **Windows**: `run.bat`

### Option 2: Docker Setup
1. **Configure**: Copy `.env.example` to `.env` and fill in your keys.
2. **Launch**: Run the following command:
   ```bash
   docker compose up -d --build
   ```

---

## ⚙️ Configuration Guide

The `.env` file controls how the bridge behaves. Here are the most important settings:

| Variable | Description |
| :--- | :--- |
| `API_PROVIDER` | `openai`, `anthropic`, `openrouter`, or `auto` (recommended). |
| `API_KEY` | Your secret API key from the provider. |
| `MODEL` | The specific model name (e.g., `gpt-4o`, `claude-3-5-sonnet`). |
| `DISCORD_BOT_TOKEN` | Your bot token from the Discord Developer Portal. |
| `STRIP_THINKING_BLOCKS` | Set to `true` to hide `<think>` tags from the chat. |

**Note for Docker users**: If using Docker, ensure your paths in `.env` (like `CHARACTER_CARD`) use the container paths (e.g., `/app/character_cards/card.png`).

## 🛠️ How It Works (Technical)

The bridge consists of two parts:
1. **The Handler**: Listens to Discord and logs messages.
2. **The Worker**: Polls for new messages, builds a prompt (including character cards and memory), calls the LLM, and sends the reply back to Discord.

For advanced settings regarding `ACK_MODE`, `REASONING` blocks, and OpenRouter-specific headers, please refer to the `.env.example` comments.

Made by Ronni & Val.