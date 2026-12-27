<div align="center">

# 🍊 Holli

### A tiny celebration, every single day.

**Holli** is the little bot behind [**Holli's Daily Days**](https://t.me/hollichannel) on Telegram.

*دنبال مناسبت‌های جالب تو هر گوشه از دنیا می‌گردیم و جالب‌ترین‌هاش رو جشن می‌گیریم* 🍊

</div>

---

Every day of the year is *somebody's* celebration — Bake Cookies Day, Go Caroling Day, National Maple Syrup Day… Holli wakes up each morning, gathers the day's observances from around the world, picks the most delightful one, and posts it to the channel in **English and Persian**, with one cozy little line about why it matters.

> 🍁 **National Maple Syrup Day**
> A little amber sweetness on a cold morning feels like a warm hug from the forest.
>
> 🍁 **روز ملی شربت افرا**
> کمی شیرینی کهربایی در صبح سرد، مثل بغل گرم جنگل است.

## How Holli works

1. **Collect** — Holli scrapes today's observances from several sources (Day of the Year, National Today, Checkiday, National Day Calendar). If one source fails, the others still work.
2. **Deduplicate** — the same celebration listed by three sites becomes one candidate.
3. **Score the fun** — candidates are ranked by a "fun factor" so the global, joyful days beat the obscure ones.
4. **Ask the LLM** — an AI model breaks ties and picks the day's winner, then writes the bilingual post in a warm, natural voice.
5. **Publish** — the post goes to [@hollichannel](https://t.me/hollichannel) via the Telegram Bot API.
6. **Repeat daily** — a GitHub Actions workflow runs Holli every morning (Asia/Tehran), no server needed.

## Tech stack

- **Python** — `requests`, `beautifulsoup4`, `openai`, `python-decouple`
- **LLM** — for selecting the best observance and writing the English + Persian text
- **Telegram Bot API** — publishing to the channel
- **GitHub Actions** — daily cron scheduling

## Run it yourself

```bash
git clone https://github.com/FatemehKhosravi002/HolliBot.git
cd HolliBot
pip install -r requirements.txt
```

Create a `.env` file (see `.env_example`) with your own keys:

```env
SELECT_DAY_API_KEY=...
TRANSLATE_API_KEY=...
TELEGRAM_TOKEN=...
```

Then:

```bash
python bot.py
```

For the scheduled version, the workflow in `.github/workflows/daily.yml` runs the bot daily using repository secrets (`DOTY_API_KEY`, `GAPGPT_API_KEY`, `TELEGRAM_TOKEN`, `CHAT_ID`).

## Say hello to Holli

- 📣 Channel: [Holli's Daily Days](https://t.me/hollichannel)
- 💌 Contact: [@Hollibox_bot](https://t.me/Hollibox_bot)

---

<div align="center">

Made with 🍊 by [Bahar](https://github.com/FatemehKhosravi002) — *one small celebration at a time.*

</div>
