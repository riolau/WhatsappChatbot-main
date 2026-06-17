# AGENTS.md — D2Place WhatsApp Chatbot

## Project overview

Flask app (`app.py:1596`) that powers a bilingual (EN/ZH) WhatsApp chatbot for **D2 Place** mall in Hong Kong. A companion Selenium scraper (`scraper.py:974`) fetches shop/event data from d2place.com into `d2place_data.json`.

## Key commands

```bash
pip install -r requirements.txt   # deps: Flask, requests, openai, selenium, serpapi, rapidfuzz, etc.
python app.py                     # Flask on :4040, debug=True
python scraper.py                 # manual scrape, then schedules daily at 02:00 HKT
```

## Architecture & entrypoints

- **`app.py`** — Flask webhook at `/webhook` (GET verify, POST receive), REST API at `/api/chat` (POST JSON `{message}`). Thread pool (20 workers) for concurrent message processing.
- **`scraper.py`** — `D2PlaceScraper` class. Uses GraphQL (`www.d2place.com/graphql`) for shops/events and Selenium (headless Chrome) for mall info pages. Runs daily at 02:00 HKT via APScheduler.
- **`d2place_data.json`** — scraped data cache (dining, shopping, play, events, mall_info). Contains `manual_info` section preserved across rescrapes. Reloaded by `app.py` at 03:00 HKT daily.

## Required environment variables

| Variable | Purpose |
|---|---|
| `QWEN_API_KEY` | Qwen LLM (dashscope-intl.aliyuncs.com) |
| `SERP_API_KEY` | SerpAPI for Google search enrichment |
| `VERIFY_TOKEN` | WhatsApp webhook verify token |
| `WHATSAPP_TOKEN` | WhatsApp Cloud API access token |
| `PHONE_NUMBER_ID` | WhatsApp phone number ID (also acts as bot's own number for dedup) |
| `LOG_RECIPIENTS` | Comma-separated WhatsApp numbers for log forwarding |
| `PUBLIC_URL` | Public base URL (e.g. ngrok) for serving images from `/Assets/` |

Only `.env` is needed locally; `.env` is gitignored.

## Third-party API details

- **Qwen**: `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` — models: `qwen-plus-latest` (text), `qwen-vl-max` (vision), `qwen2-audio-instruct` (transcription). 75s timeout, 2 retries with exponential backoff.
- **WhatsApp Cloud API**: v16.0 at `graph.facebook.com/v16.0/{PHONE_NUMBER_ID}/messages`.
- **SerpAPI**: `serpapi.com/search` with `gl=hk`.
- **ffmpeg** must be on PATH for audio (OGG→MP3, 16kHz mono). Debug audio written to `debug_incoming_audio.bin` and `debug_converted_audio.mp3`.

## Key code conventions

- Contact info (HK phone numbers, emails) is stripped from scraped data (`strip_contact_info`) and LLM replies (`remove_contact_info`) before sending.
- The LLM receives the full JSON dump as a system message. It is instructed to deny queries about venues outside D2 Place / LAWSGROUP.
- Fuzzy matching via `rapidfuzz` with default threshold 80. `fuzzy_match` handles whole-word matching for short ASCII phrases to avoid false positives (e.g. "hi" inside "fashion").
- Small talk (greetings, thanks, farewells) is handled locally without calling Qwen.
- Parking queries trigger `send_parking_images` (4 local files in `Assets/`).
- Duplicate message IDs are tracked and dropped within a 1-hour window.

## Production deployment (Alibaba Cloud ECS, Ubuntu 22.04)

- systemd units: `d2place-app.service`, `d2place-scraper.service`, `ngrok.service`
- Exposed via ngrok at `https://chatbot.d2place.com/webhook`
- View logs: `journalctl -u d2place-app.service -f`
- Update: `git pull && systemctl restart d2place-app.service`

## Testing / verification

- No test suite. Run the app and send a message to the webhook or `POST /api/chat` with `{"message": "..."}`.
- Scraper output is validated by inspecting `d2place_data.json` structure.
- Manual WhatsApp test: message +852 5600 6992.
