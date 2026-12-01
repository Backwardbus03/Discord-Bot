# Competitive Programming Contest Reminder Discord Bot

A Discord bot built with `discord.py` that tracks upcoming competitive programming contests across **LeetCode**, **Codeforces**, **CodeChef**, and **AtCoder** using the [Clist API](https://clist.by/), posts daily schedules, and sends personalized DM reminders stored in **Supabase**.

## Features

- **Daily Contest Digest (`daily_notify`)**: Automatically posts today's scheduled contests (in IST) to each server's `#notify` channel at `02:30 UTC` (`08:00 AM IST`) with an interactive dropdown menu to subscribe to reminders.
- **5-Minute Channel Alerts (`send_link`)**: Checks every minute and posts a reminder with the contest link in `#notify` 5 minutes before a contest starts.
- **Personal DM Reminders (`check_reminders`)**: Sends a direct message 30 minutes before a user's selected contest starts, backed by a `reminders` table in Supabase.
- **Interactive Contest Picker (`!remind`)**: Fetches upcoming contests and presents a Discord UI dropdown (`ContestSelect` / `ContestView`) so users can opt into 30-minute DM reminders.
- **Rate-Limit & Cache Protection**: Uses a 3-minute in-memory cache for Clist API queries (`test.py`), per-user/channel command cooldowns, and HTTP 429 retry/backoff handling.
- **Keep-Alive Endpoint**: Runs a lightweight Flask server (`/` returning `"Bot is alive"`) on `0.0.0.0:$PORT` (default `8080`).

## Commands

| Command | Description |
| :--- | :--- |
| `!remind` | Lists upcoming contests with an interactive dropdown to set a 30-minute DM reminder. |
| `!commands` / `!help` | Displays the bot's command reference embed. |
| `!roll [sides]` | Rolls a die with the specified number of sides (defaults to `6`). |

## Project Structure

- `main.py` — Discord bot client, commands, interactive UI views, scheduled tasks, Supabase integration, and Flask keep-alive server.
- `test.py` — Clist API v4 client (`fetch_contests`, `fetch_upcoming_contests`) with response sanitization and in-memory caching.
- `requirements.txt` — Python dependencies.

## Local Setup

1. **Clone the repository and create a virtual environment:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Configure environment variables:**
   Create a `.env` file in the project root with the following variables:
   ```env
   DISCORD_TOKEN=your_discord_bot_token
   SUPABASE_URL=your_supabase_project_url
   SUPABASE_KEY=your_supabase_api_key
   CLIST_USERNAME=your_clist_username
   CLIST_API=your_clist_api_key
   PORT=8080
   ```

3. **Run the bot:**
   ```bash
   python main.py
   ```

> **Note:** Make sure the **Message Content Intent** is enabled for your bot in the Discord Developer Portal, and that target servers have a `#notify` text channel where the bot has `Send Messages` and `Embed Links` permissions.

## Cloud Deployment (Azure VM)
This bot was deployed and hosted continuously on a **Microsoft Azure Ubuntu Virtual Machine**:
1. Provisioned an Azure Linux VM and configured Network Security Group (NSG) rules for SSH access.
2. Configured environment variables (`DISCORD_TOKEN`) securely on the server.
3. Ran the bot as a persistent background process (`systemd` / `tmux`) for 24/7 uptime, later decommissioning the instance to optimize cloud compute costs.

