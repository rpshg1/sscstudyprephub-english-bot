# SSC Study Prep Hub — 3x Daily English Telegram Automation

A **100% cloud-autonomous** Telegram bot pipeline powered by **GitHub Actions** + **Google Gemini (`gemini-3.8-flash`)** that posts exam-focused English capsules to `@sscstudyprephub` **3 times every day** — completely hands-free, even when your laptop is shut down.

---

## Daily Schedule (IST)

| Slot | Target Time (IST) | Workflow Dispatch / Cron (UTC) | Content (5 items each = 10/post) |
|---|---|---|---|
| **Morning** | `7:00 AM IST` | `28 1 * * *` / `morning_dose` | 5 Vocabulary Words + 5 One-Word Substitutions (OWS) |
| **Afternoon** | `1:00 PM IST` | `28 7 * * *` / `afternoon_dose` | 5 Idioms & Phrases + 5 Synonyms & Antonyms |
| **Evening** | `7:00 PM IST` | `28 13 * * *` / `evening_dose` | 5 Homonyms & Homophones + 5 Spelling Boosters |

- **Zero Repeats**: Every posted item is saved to `data/history.json` and automatically committed back to GitHub so words never repeat.
- **Exact-Time Delivery via `cron-job.org` (Required for exact 7 AM / 1 PM / 7 PM IST)**: GitHub Actions' native `schedule` cron queue frequently delays runs by 7–14 hours. Connecting free `cron-job.org` triggers to `workflow_dispatch` (or `repository_dispatch`) fires each workflow within **2 seconds** at **7:00 AM**, **1:00 PM**, and **7:00 PM IST**.
- **Time-of-Day Fallback for Delayed Schedules**: If a native GitHub `schedule` run is delayed (even to the next morning), it automatically adapts to the **current IST time and current IST date** (e.g., running in the morning posts `Morning Dose` with that same morning's date) and skips cleanly if already posted. During quiet night hours (`10:30 PM – 6:30 AM IST`), late scheduled posts are sent silently (`disable_notification=True`).

---

## Exact-Time Webhook Setup (Optional, 2 Minutes via `cron-job.org`)

Use the same `Authorization: Bearer YOUR_GITHUB_TOKEN` header you use for `telegram-govt-quiz-bot`, with **Request Method: `POST`** and headers `Accept: application/vnd.github.v3+json`, `User-Agent: cron-job-org`:

1. **Morning (`07:00` Asia/Kolkata):**
   - URL: `https://api.github.com/repos/rpshg1/sscstudyprephub-english-bot/actions/workflows/english_morning.yml/dispatches`
   - Body: `{"ref": "main"}`
2. **Afternoon (`13:00` Asia/Kolkata):**
   - URL: `https://api.github.com/repos/rpshg1/sscstudyprephub-english-bot/actions/workflows/english_afternoon.yml/dispatches`
   - Body: `{"ref": "main"}`
3. **Evening (`19:00` Asia/Kolkata):**
   - URL: `https://api.github.com/repos/rpshg1/sscstudyprephub-english-bot/actions/workflows/english_evening.yml/dispatches`
   - Body: `{"ref": "main"}`

*(Alternative `repository_dispatch` URL: `https://api.github.com/repos/rpshg1/sscstudyprephub-english-bot/dispatches` with body `{"event_type": "morning_dose"}`, `"afternoon_dose"`, or `"evening_dose"`.)*

---

## GitHub Secrets Setup

Open your repo → **Settings** → **Secrets and variables** → **Actions**:
- `TELEGRAM_BOT_TOKEN` = *(your BotFather token)*
- `GEMINI_API_KEY` = *(your Google AI Studio key)*
- `TELEGRAM_CHAT_ID` = `@sscstudyprephub` *(optional, defaults to `@sscstudyprephub`)*

---

## Manual Testing

From **Actions** → pick any workflow → click **Run workflow**:
- Set `dry_run: true` to preview output in logs without posting to Telegram.
- Set `dry_run: false` to post immediately to `@sscstudyprephub`.

Local testing:

```bash
pip install -r requirements.txt
cp .env.example .env
# Fill GEMINI_API_KEY and TELEGRAM_BOT_TOKEN in .env
python -m src.main --slot morning --dry-run
```
