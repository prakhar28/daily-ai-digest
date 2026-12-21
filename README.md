# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-21)

- [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) · ▲ 2923 · [961 comments](https://news.ycombinator.com/item?id=50965083)
- [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc) · ▲ 2146 · [528 comments](https://news.ycombinator.com/item?id=50966598)
- [Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/) · ▲ 1695 · [398 comments](https://news.ycombinator.com/item?id=50940325)
- [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/) · ▲ 1675 · [884 comments](https://news.ycombinator.com/item?id=50983207)
- [Block Anthropic traffic from your websites](https://github.com/LEXUGE/robotic) · ▲ 1619 · [654 comments](https://news.ycombinator.com/item?id=50976255)

### 🗂️ Last 14 days

- [2026-12-21](digests/2026/12/2026-12-21.md)
- [2026-12-20](digests/2026/12/2026-12-20.md)
- [2026-12-19](digests/2026/12/2026-12-19.md)
- [2026-12-18](digests/2026/12/2026-12-18.md)
- [2026-12-17](digests/2026/12/2026-12-17.md)
- [2026-12-16](digests/2026/12/2026-12-16.md)
- [2026-12-15](digests/2026/12/2026-12-15.md)
- [2026-12-14](digests/2026/12/2026-12-14.md)
- [2026-12-13](digests/2026/12/2026-12-13.md)
- [2026-12-12](digests/2026/12/2026-12-12.md)
- [2026-12-11](digests/2026/12/2026-12-11.md)
- [2026-12-10](digests/2026/12/2026-12-10.md)
- [2026-12-09](digests/2026/12/2026-12-09.md)
- [2026-12-08](digests/2026/12/2026-12-08.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
