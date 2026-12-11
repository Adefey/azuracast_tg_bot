# AzuraCast Telegram Bot

FastAPI + Telegram bot for multi-station [AzuraCast](https://www.azuracast.com/) setups.

## Features
- **`POST /webhook`** — posts "Now Playing" updates on track changes (main station + any genre station with `> 0` listeners).
- **`00:00` cron / `POST /nightly`** — unpins old bot messages and pins an updated station list + today's schedule for the main station.
- **`GET /station_content`** — serves a cached (5 min TTL) HTML music catalog styled from your AzuraCast instance.
- **`GET /health`** — health check.

## Requirements
- **One main station:** only `MAIN_STATION_ID` holds the schedule and full library; other stations are treated as genre stations.
- **Playlist name == Folder name:** each enabled playlist on the main station must have a matching top-level folder with the exact same name (`default`, `Disabled`, `Jingle`, and disabled playlists are skipped).
- **Shallow folder structure:** only the immediate level inside each playlist folder is read (subfolders as `Artist - Album` or collections; loose files grouped by `artist`/`title` tags).
- Bot must be an admin in `CHAT_ID` with post and pin permissions.

## Config (`config.env`)
```env
AZURACAST_API_KEY=...
AZURACAST_URL=https://radio.example.com
CHAT_ID=@channel_or_chat_id
MAIN_STATION_ID=1
TELEGRAM_API_KEY=...
TELEGRAM_CHANNEL_URL=https://t.me/your_channel
```

## Run
```bash
git clone https://github.com/Adefey/azuracast_tg_bot.git
cd azuracast_tg_bot
nano config.env # Write your config inside
docker compose up -d --build
```
Don't forget to add Generic Web Hook in AzuraCast for your Main station
