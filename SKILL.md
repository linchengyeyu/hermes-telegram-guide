---
name: hermes-telegram-setup
description: "Connect Telegram to Hermes Agent — full setup from bot creation to advanced topic mode."
version: 1.0.0
author: linchengyeyu
license: MIT
tags: [hermes, telegram, gateway, messaging, setup]
---

# Hermes × Telegram Setup Guide

Complete walkthrough for connecting Telegram to Hermes Agent. From zero to "I can control my AI agent from my phone" in 10 minutes.

**Prerequisites:** Hermes Agent installed and running (`hermes` command works).

---

## Step 1: Create a Telegram Bot

1. Open Telegram, search **@BotFather**
2. Send `/newbot`
3. Give it a display name (e.g. `My Hermes`)
4. Give it a username ending in `bot` (e.g. `my_hermes_bot`)
5. BotFather returns a **token** like:
   ```
   7123456789:AAHxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
   ```
6. **Save this token** — you'll need it next.

> 💡 You can also set a profile picture and description via BotFather (`/setuserpic`, `/setdescription`) — optional but nice.

---

## Step 2: Add Token to Hermes

Write the token into Hermes's `.env` file:

```bash
echo 'TELEGRAM_BOT_TOKEN=YOUR_TOKEN_HERE' >> ~/.hermes/.env
```

Or use the hermes CLI (if available in your version):

```bash
hermes config set gateway.platforms.telegram.enabled true
```

**Verify the token is written:**

```bash
grep TELEGRAM ~/.hermes/.env
```

You should see your token. If the value looks truncated, rewrite it using Python to avoid shell escaping issues:

```python
# python3
with open(os.path.expanduser("~/.hermes/.env"), "r") as f:
    lines = f.readlines()
lines = [l for l in lines if not l.startswith("TELEGRAM_BOT_TOKEN=")]
lines.append(f"TELEGRAM_BOT_TOKEN=YOUR_FULL_TOKEN\n")
with open(os.path.expanduser("~/.hermes/.env"), "w") as f:
    f.writelines(lines)
```

---

## Step 3: Start / Restart the Gateway

If the gateway isn't running yet:

```bash
hermes gateway install    # Install as background service
hermes gateway start     # Start it
```

If it's already running, restart to pick up the new token:

```bash
hermes gateway restart
```

> ⚠️ If you're running inside a Hermes session (TUI or gateway), `hermes gateway restart` will be blocked — it would kill itself. Run it from a **separate terminal** or use:
> ```bash
> launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway
> ```

---

## Step 4: Verify the Connection

Check the gateway logs:

```bash
grep -i 'telegram' ~/.hermes/logs/gateway.log | tail -10
```

You should see:
```
Connecting to telegram...
[Telegram] Connected to Telegram (polling mode)
✓ telegram connected
```

Also check platform status:

```bash
hermes status --all
```

Look for: `Telegram  ✓ configured`

---

## Step 5: Pair Your Account (First Message)

1. Open Telegram, find your bot (e.g. `t.me/my_hermes_bot`)
2. Tap **Start** or send `/start`
3. The bot replies with a **pairing code**:
   ```
   Here's your pairing code: ABC123XY
   Ask the bot owner to run:
   hermes pairing approve telegram ABC123XY
   ```
4. In your terminal, run the approve command:
   ```bash
   hermes pairing approve telegram ABC123XY
   ```
5. You'll see:
   ```
   Approved! User <name> (<id>) on telegram can now use the bot~
   ```
6. Send another message to the bot — it should respond normally now.

---

## Step 6: Set Home Channel

The bot will prompt:
```
📬 No home channel is set for Telegram.
Type /sethome to make this chat your home channel.
```

Send `/sethome` in the Telegram chat. This makes it the default delivery target for:
- Cron job results
- Cross-platform messages
- Background task notifications

Verify:
```bash
hermes status --all | grep Telegram
# Should show: Telegram  ✓ configured (home: <your_user_id>)
```

---

## ✅ Setup Complete

You can now:
- **Send messages** to Hermes from your phone
- **Receive cron push notifications** on Telegram
- **Send voice messages** — auto-transcribed to text (requires STT setup)
- **Send images/screenshots** — Hermes can analyze them
- **Approve/deny commands** with inline buttons

---

## Advanced: Topic Mode (Multi-Session)

Topic mode lets you split your bot DM into multiple independent sessions — each topic is a separate conversation with fresh context.

### Enable Topics in BotFather

1. Open **@BotFather** → `/mybots` → select your bot
2. **Bot Settings** → **Topics in private chats** → Turn ON
3. If you don't see this option, your Telegram account may not have the feature yet (gradual rollout). You can still try `/topic` — Hermes will check.

### Activate Topic Mode

In your bot DM, send:

```
/topic
```

Hermes enables multi-session mode. Your chat interface changes:
- **All Messages** appears at the top — this is where you create new topics
- **The root DM** becomes a system lobby (only `/topic`, `/status`, `/help` commands)
- Each new topic = independent Hermes session

### Create Topics

1. Tap **All Messages** at the top of the bot chat
2. Send any message — Telegram creates a new topic automatically
3. Name topics by project: "公众号", "爬虫", "日常", etc.

### Topic Commands

| Command | Where | What it does |
|---------|-------|--------------|
| `/topic` | Lobby | Enable / check status |
| `/topic help` | Lobby | Show help |
| `/topic off` | Lobby | Disable topic mode |
| `/new` | Inside a topic | Reset that topic's session |
| `/topic <session-id>` | Inside a topic | Restore an old session |

---

## Advanced: Cron Push to Telegram

Once Telegram is your home channel, cron jobs deliver results there automatically.

**Create a cron job that pushes to Telegram:**

```bash
hermes cron create "0 9 * * *" --prompt "Summarize today's AI news" --deliver origin
```

Since `origin` = home channel = Telegram, results land on your phone.

**Push to a specific topic** (if topic mode is on): use `deliver='telegram:<chat_id>:<thread_id>'` in the cronjob tool.

---

## Advanced: Voice Messages

Hermes auto-transcribes Telegram voice messages. To enable STT:

**Option A: Local (Free, recommended)**
```bash
pip install faster-whisper
```
Then in config:
```yaml
stt:
  enabled: true
  provider: local
  local:
    model: base    # tiny, base, small, medium, large-v3
```

**Option B: Groq Whisper (Free tier)**
```bash
echo 'GROQ_API_KEY=your_key' >> ~/.hermes/.env
```
```yaml
stt:
  enabled: true
  provider: groq
```

After changing config: restart gateway (`hermes gateway restart` from a separate terminal).

---

## Advanced: Voice Replies (TTS)

Make Hermes reply with voice messages:

In Telegram, send:
```
/voice tts
```

Toggle off: `/voice off`

Configure TTS provider in `config.yaml`:
```yaml
tts:
  provider: edge    # Free, default. Also: openai, elevenlabs, minimax
```

---

## Troubleshooting

### Bot doesn't respond

1. Check token is correct:
   ```bash
   grep TELEGRAM ~/.hermes/.env
   ```
2. Check gateway is running:
   ```bash
   hermes gateway status
   ```
3. Check logs for errors:
   ```bash
   grep -i 'telegram.*error\|telegram.*fail' ~/.hermes/logs/gateway.log | tail -10
   ```

### "I don't recognize you yet" loop

You need to approve the pairing code:
```bash
hermes pairing approve telegram <CODE>
```

### Token looks truncated

Shell escaping can mangle tokens. Rewrite using Python (see Step 2).

### Gateway won't restart from inside a session

Run from a **separate terminal**:
```bash
hermes gateway restart
```

Or force-restart via launchctl:
```bash
launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway
```

### Telegram 429 / rate limit

Telegram has API limits. If you hit them:
- Reduce message frequency
- Check for loops in cron jobs that might be spamming
- Long messages are auto-split; this is normal

### BotFather has no "Topics" option

The feature is rolling out gradually. Try `/topic` anyway — Hermes checks BotFather's threads setting programmatically and may still be able to enable it.

---

## Configuration Reference

All Telegram-specific config in `config.yaml`:

```yaml
gateway:
  platforms:
    telegram:
      streaming: true              # Stream responses word-by-word
      reactions: false             # React to messages with emoji
      allowed_chats: ''            # Restrict to specific chat IDs
      extra:
        rich_messages: true        # Markdown formatting in messages
        rich_drafts: false         # Rich formatting in draft messages
```

Environment variables in `.env`:
```
TELEGRAM_BOT_TOKEN=123456789:ABCdef...
```

---

## Platform Comparison

| Feature | Telegram | Discord | WeChat | Feishu |
|---------|----------|---------|--------|--------|
| Cron push | ✅ Native | ✅ | ⚠️ Limited | ✅ |
| Voice input | ✅ | ❌ | ⚠️ | ❌ |
| Voice output (TTS) | ✅ | ❌ | ❌ | ❌ |
| Inline buttons | ✅ | ✅ | ❌ | ❌ |
| Topic/Thread sessions | ✅ | ✅ | ❌ | ❌ |
| Image support | ✅ | ✅ | ⚠️ | ✅ |
| Rate limits | Generous | Generous | Strict | Moderate |
| Setup difficulty | Easy | Easy | Hard | Medium |

**Telegram is the recommended platform for Hermes gateway.**

---

*This skill is open-source under MIT license.*
*Author: linchengyeyu · GitHub: https://github.com/linchengyeyu*
