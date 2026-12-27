# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-27)

- [Japan's word of the year is 'gyurareru', a term for losing your job to AI](https://www.nippon.com/en/articles/-/58275) · ▲ 384 · [216 comments](https://news.ycombinator.com/item?id=51072023)
- [Abandonment of safe medical advice by LLMs under patient resistance](https://www.science.org/doi/10.1126/science.ael6556?referrer=https%3A%2F%2Fvix.ing%2F) · ▲ 215 · [223 comments](https://news.ycombinator.com/item?id=51058031)
- [Ask HN: How are you hoping to build a business in the AI era?](https://news.ycombinator.com/item?id=51063812) · ▲ 210 · [337 comments](https://news.ycombinator.com/item?id=51063812)
- [Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share) · ▲ 206 · [132 comments](https://news.ycombinator.com/item?id=51073598)
- [Intel GPU D270: Software Ready for Evolving AI Models](https://www.intel.com/content/www/us/en/newsroom/news/artificial-intelligence/gpu-d270-frontier-ai-models.html) · ▲ 118 · [59 comments](https://news.ycombinator.com/item?id=51070459)

### 🗂️ Last 14 days

- [2026-12-27](digests/2026/12/2026-12-27.md)
- [2026-12-26](digests/2026/12/2026-12-26.md)
- [2026-12-25](digests/2026/12/2026-12-25.md)
- [2026-12-24](digests/2026/12/2026-12-24.md)
- [2026-12-23](digests/2026/12/2026-12-23.md)
- [2026-12-22](digests/2026/12/2026-12-22.md)
- [2026-12-21](digests/2026/12/2026-12-21.md)
- [2026-12-20](digests/2026/12/2026-12-20.md)
- [2026-12-19](digests/2026/12/2026-12-19.md)
- [2026-12-18](digests/2026/12/2026-12-18.md)
- [2026-12-17](digests/2026/12/2026-12-17.md)
- [2026-12-16](digests/2026/12/2026-12-16.md)
- [2026-12-15](digests/2026/12/2026-12-15.md)
- [2026-12-14](digests/2026/12/2026-12-14.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
