# Maroa Assistant (`@Maroa_assistant_bot`)

Personal Telegram assistant and inquiry forwarder built with **Python**, `python-telegram-bot`, and **Google Gemini** (`google-genai`), plus a BDR inbound lead research and MEDDIC qualification pipeline.

**Live Bot:** [t.me/Maroa_assistant_bot](https://t.me/Maroa_assistant_bot)  
**Portfolio:** [brian-maroa-portfolio.vercel.app](https://brian-maroa-portfolio.vercel.app)

---

## Features

- **Interactive Inline Keyboard Menu:** Quick buttons for *About Brian*, *Skills & Projects*, *Contact Details*, *Leave a Message*, and *How to Chat with Brian's AI* (`bot.py`).
- **Gemini AI Assistant:** Answers visitor, client, and recruiter questions using structured profile context from `profile_data.json` (`ai_service.py`).
- **Two-Way Inquiry Forwarding:** Visitors can leave a message that forwards to the owner (`OWNER_CHAT_ID`), with reply mapping (`reply_map`) so replies route straight back to the visitor.
- **24/7 Cloud Health Check:** Built-in lightweight HTTP server (`PORT`, default `8080`) for Render/Koyeb uptime checks.
- **BDR Research & MEDDIC Automation:** Automated prospect scraping, MEDDIC AI qualification, HubSpot CRM sync, and Telegram briefings (`lead_automation.py`, detailed in [BDR_AUTOMATION_DOCUMENTATION.md](BDR_AUTOMATION_DOCUMENTATION.md)).

---

## Tech Stack

- **Language:** Python 3.10+
- **Bot Framework:** `python-telegram-bot >= 21.0`
- **AI:** `google-genai >= 0.1.0`
- **Config:** `python-dotenv >= 1.0.0`

---

## Project Structure

```text
├── bot.py                           # Main Telegram bot, handlers & health server
├── ai_service.py                    # Google Gemini integration
├── config.py                        # Env loader & profile formatters
├── profile_data.json                # Structured bio, skills, projects & FAQs
├── lead_automation.py               # Inbound lead scraper & HubSpot MEDDIC flow
├── BDR_AUTOMATION_DOCUMENTATION.md  # Architecture doc for the BDR workflow
└── requirements.txt
```

---

## Local Setup

1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Create a `.env` file with your credentials:
   ```env
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token
   GEMINI_API_KEY=your_gemini_api_key
   OWNER_CHAT_ID=your_numeric_telegram_id
   PORT=8080
   ```
3. Run the bot:
   ```bash
   python bot.py
   ```
