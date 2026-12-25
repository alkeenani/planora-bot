# Planora Bot — Backend API & Telegram Assistant

The Node.js backend behind Planora, a smart task planner: send a task to the Telegram bot as text or a voice note (Egyptian Arabic works), and it is parsed by AI, stored in SQLite, synced to the Planora app, and reminded back to you 10 minutes before it starts.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-26A5E4?logo=telegram&logoColor=white)

> This is a backend service with no web UI, so there is no screenshot — the interface is the Telegram chat itself (`@planora_assistant_bot`, per the original project notes) plus the REST endpoints below.

## Features

- **Natural-language task creation** — message the bot in Egyptian Arabic or English; Groq-hosted Llama 3.1 (`llama-3.1-8b-instant`) extracts intent, title, category, date, and start/end times as structured JSON
- **Voice notes** — Telegram voice messages are transcribed with Groq Whisper (`whisper-large-v3-turbo`); the bot echoes what it heard and waits for your confirmation ("تمام" / "أيوة") before saving, and supports cancel
- **Three intents** — `create` a task, `query` what's on your plate (bot replies with a categorized summary), and `update` a task's status by name
- **Categories** — tasks, diary entries (accomplishments), subjects, and courses, each with its own icon in summaries
- **Bot commands** — `/start` (welcome), `/myid` (your Telegram user ID, to link the app), `/verify` (confirm linking and count your tasks)
- **Reminders** — a `node-cron` job checks every minute and messages you 10 minutes before a pending task's start time
- **App sync API** — REST endpoints the Planora (Flutter) app uses to fetch a user's bot-created tasks and create tasks directly
- **Egyptian-Arabic personality** — replies are written in warm Egyptian slang, matching how the user actually talks

## Tech stack

- **Node.js 18+ / Express 4** — HTTP server and webhook routing
- **SQLite** (`sqlite3`) — single-file local database (`planora.db`, git-ignored)
- **Telegram Bot API** — webhook updates in, `sendMessage` out (via Axios)
- **Groq API** — Llama 3.1 for parsing, Whisper for speech-to-text
- **node-cron** — reminder scheduler; **dotenv** for configuration

## API endpoints

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/` | Health check — "Planora Backend API is running." |
| `POST` | `/webhook` | Telegram webhook: commands, text, and voice messages |
| `GET` | `/tasks/user/:id` | All tasks for a Telegram user ID, ordered by date/time (app sync) |
| `POST` | `/tasks/from-telegram` | Create a task directly (`title` and `user_id` required) |

Example:

```bash
curl -X POST http://localhost:3000/tasks/from-telegram \
  -H "Content-Type: application/json" \
  -d '{"title":"Study databases","user_id":123456,"date":"2026-12-26","start_time":"09:00","category":"subject"}'
```

## Getting started

Requirements: Node.js 18+, a Telegram bot token (from @BotFather), and a Groq API key.

```bash
git clone https://github.com/alkeenani/planora-bot.git
cd planora-bot
npm install
```

Create a `.env` file (never commit it — it is git-ignored):

```env
TELEGRAM_BOT_TOKEN=your-telegram-bot-token
GROQ_API_KEY=your-groq-api-key
PORT=3000
```

> Note: `GROQ_API_KEY` is the primary variable for the Groq key (the code validates that it starts with `gsk_`). For backward compatibility with existing deployments, the legacy `GEMINI_API_KEY` name is still accepted as a fallback if `GROQ_API_KEY` is not set.

```bash
npm start        # node server.js
npm run dev      # nodemon server.js (auto-restart)
```

The SQLite database and `tasks` table are created automatically on first run. To receive Telegram updates, expose the server over HTTPS (e.g. a tunnel or a deployed host) and point your bot's webhook at `https://your-host/webhook`.

## Project structure

```text
planora-bot/
├── server.js                  # Express app, routes, per-minute reminder cron
├── database.js                # SQLite setup + tasks table (with column migrations)
├── routes/
│   └── webhook.js             # Telegram update handling: commands, intents, confirmations
├── controllers/
│   └── taskController.js      # Task create/list/summary/status-update logic
├── services/
│   ├── aiParser.js            # Groq Llama: text -> structured task JSON
│   ├── speechToText.js        # Telegram voice download + Groq Whisper transcription
│   └── telegramService.js     # sendMessage / file download helpers
└── test_backend_sync.js       # Manual backend sync check script
```

## How it works

1. Telegram posts each message to `/webhook`.
2. Voice notes are downloaded from Telegram and transcribed; text goes straight to the parser.
3. The AI parser returns an intent (`create` / `query` / `update`) plus structured task data and a ready-to-send Egyptian-Arabic reply.
4. Voice-created tasks need an explicit confirmation reply before they are saved; text tasks save immediately.
5. Tasks land in SQLite keyed by Telegram `user_id`, which is how the Planora app fetches them back.

## What I learned

- Designing a webhook-driven bot: commands, free-text intents, and multi-step confirmation state per chat
- Prompting an LLM to return strict JSON (intent + fields + localized reply) and validating it before touching the database
- Chaining services — Telegram file download → Whisper transcription → LLM parsing → SQLite → cron reminders — into one small backend

## Author

**Mohamed Ebrahim** — MERN Stack / Front-End Developer

- Portfolio: https://my-portfolio-alkenani.vercel.app/
- LinkedIn: https://www.linkedin.com/in/mohamed-alkenani/
- GitHub: [@alkeenani](https://github.com/alkeenani)
