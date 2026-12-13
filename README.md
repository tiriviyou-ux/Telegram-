# SEYHA BOT 24 H — Railway

## Deploy
1. Extract this ZIP.
2. Upload the CONTENTS of this folder to the root of a GitHub repository.
3. In Railway, deploy that GitHub repository.
4. Add Railway Variable:
   - BOT_TOKEN = a NEW token generated with @BotFather
   - GEMINI_API_KEY = optional; only if using Gemini features
5. Railway uses the Procfile worker command: `python bot.py`.

## Important
- Do not commit BOT_TOKEN, `.env`, `config.json`, or `bot_state.json`.
- The owner Telegram ID remains configured in `bot.py`; no ADMIN_ID variable is needed.
- This bot uses local JSON files for configuration and balances/stock state.
  Attach a Railway Volume at the project working directory or migrate state to a
  persistent database, otherwise local state may be lost on redeploy/restart.
- Syntax was checked locally; live Telegram, ABA payment, and Railway deployment
  have not been tested.
