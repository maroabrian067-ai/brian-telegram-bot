# Maroa Assistant (@Maroa_assistant_bot)

A 24/7 Telegram assistant built with **Python** (`python-telegram-bot`) and **Google Gemini** (`google-genai`) that answers recruiter and client questions about Brian Maroa's work, services, and availability.

**Live Bot:** [t.me/Maroa_assistant_bot](https://t.me/Maroa_assistant_bot)

## Features

- Interactive inline keyboard navigation (`InlineKeyboardButton` / `InlineKeyboardMarkup`) for quick topic selection
- Context-aware Q&A powered by the Google Gemini SDK (`google-genai`)
- Instant links to live projects, skills summary, WhatsApp contact, and portfolio

## Tech Stack

- Python 3
- `python-telegram-bot==21.10`
- `google-genai` (Google Gemini API)

## Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Set the required environment variables:
   ```bash
   export TELEGRAM_BOT_TOKEN="your_bot_token"
   export GEMINI_API_KEY="your_gemini_api_key"
   ```
3. Run the bot:
   ```bash
   python bot.py
   ```