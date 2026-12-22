# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-22)

- [Block Anthropic traffic from your websites](https://github.com/LEXUGE/robotic) · ▲ 1654 · [654 comments](https://news.ycombinator.com/item?id=50976255)
- [Claude won't finish an XSS audit on my own website without “Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) · ▲ 1586 · [477 comments](https://news.ycombinator.com/item?id=51002442)
- [I'm canceling my Anthropic Max subscription](https://news.ycombinator.com/item?id=51002983) · ▲ 1229 · [338 comments](https://news.ycombinator.com/item?id=51002983)
- [Ask HN: Any way we could have an additional, non-AI frontpage?](https://news.ycombinator.com/item?id=51004044) · ▲ 1206 · [522 comments](https://news.ycombinator.com/item?id=51004044)
- [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) · ▲ 1167 · [603 comments](https://news.ycombinator.com/item?id=51000839)

### 🗂️ Last 14 days

- [2026-12-22](digests/2026/12/2026-12-22.md)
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
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
