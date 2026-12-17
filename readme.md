# TELEGRAM / MESSAGE ROUTER

<p align="center"><strong>FILTER MESSAGES. ROUTE UPDATES. KEEP GROUPS IN SYNC.</strong></p>
<p align="center"><code>PYTHON</code> · <code>TELEGRAM BOT API</code> · <code>MESSAGE AUTOMATION</code></p>

A Telegram automation bot designed to monitor multiple source groups and forward selected messages to a target group. It supports configurable source groups, message filtering, and group-management commands.

## Capabilities

- Monitor up to five configured source groups (as described by the project).
- Forward eligible messages to a target group.
- Apply text/pattern filters to reduce unwanted forwards.
- Add or remove source and target groups through bot commands.

## Run locally

**Prerequisites:** Python and a Telegram bot token created through [BotFather](https://t.me/BotFather).

```bash
git clone https://github.com/01neelesh/Forward_Master_Bot.git
cd Forward_Master_Bot
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Configure secrets safely

Never paste a real bot token into source code, commit it, or share it in screenshots.

Use environment variables or a local `.env` file if the application configuration supports it. For example:

```env
TELEGRAM_BOT_TOKEN=replace_with_your_local_token
```

If the current code still defines `API_TOKEN` directly in `bot.py`, refactor it to read from the environment before deploying. Keep local secret files out of Git.

## Before deployment

- Add a clear configuration section for source and destination chat IDs.
- Confirm the bot has the required permissions in each group.
- Test filters with sample messages before enabling forwarding.
- Add logging that avoids exposing bot tokens or private message contents.
- Respect each group's rules and obtain permission before relaying messages.

---

A small automation project built around reducing repetitive message handling.