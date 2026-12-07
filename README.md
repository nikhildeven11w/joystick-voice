# VoxCord — Natural Human-Voice Discord TTS Bot

This Discord bot streams natural, human-sounding speech directly into Discord voice channels using Gemini 3.8 Flash TTS (`v1beta`) and FFmpeg (24kHz mono PCM resampled cleanly to 48kHz stereo Opus).

## 1. Discord Developer Portal Setup
1. Open the Discord Developer Portal and create a **New Application**.
2. Go to **Bot** -> Click **Reset Token** and copy your `DISCORD_TOKEN`.
3. Under **Privileged Gateway Intents**, enable **Message Content Intent**.
4. Go to **OAuth2 -> URL Generator**, check `bot` and `applications.commands`.
5. Under Bot Permissions, check: `Connect`, `Speak`, `Send Messages`, `Read Message History`.
6. Open the generated URL to invite the bot to your Discord server.

## 2. Install & Run
```bash
npm install
cp .env.example .env
# Add DISCORD_TOKEN, DISCORD_CLIENT_ID, and GEMINI_API_KEY inside .env
npm run start
```

## 3. Commands
- `/say <text>` — Joins your VC and speaks naturally.
- `!say <text>` — Prefix command shortcut in chat.
- `/voice <name>` — Switch between Puck, Kore, Fenrir, Zephyr, and Charon.
- `/style <prompt>` — Adjust speaking tone (e.g. "Speak casually like a late-night friend").
- `/join` & `/leave` — Control voice channel connection.
