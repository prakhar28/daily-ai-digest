# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2027-01-01)

- [Ask HN: Good alternatives to Claude?](https://news.ycombinator.com/item?id=51139409) · ▲ 527 · [343 comments](https://news.ycombinator.com/item?id=51139409)
- [Tell HN: You can't ever change your Anthropic email](https://news.ycombinator.com/item?id=51145835) · ▲ 390 · [256 comments](https://news.ycombinator.com/item?id=51145835)
- [Silicon Valley's obsession with AI looks a lot like religion (2024)](https://thereader.mitpress.mit.edu/silicon-valleys-obsession-with-ai-looks-a-lot-like-religion/) · ▲ 371 · [315 comments](https://news.ycombinator.com/item?id=51147543)
- ["Good Enough" Local Inference on Mac](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) · ▲ 278 · [158 comments](https://news.ycombinator.com/item?id=51132881)
- [Honest errors or fraud? AI audits of scientific papers raise host of questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) · ▲ 208 · [171 comments](https://news.ycombinator.com/item?id=51139415)

### 🗂️ Last 14 days

- [2027-01-01](digests/2027/01/2027-01-01.md)
- [2026-12-31](digests/2026/12/2026-12-31.md)
- [2026-12-30](digests/2026/12/2026-12-30.md)
- [2026-12-29](digests/2026/12/2026-12-29.md)
- [2026-12-28](digests/2026/12/2026-12-28.md)
- [2026-12-27](digests/2026/12/2026-12-27.md)
- [2026-12-26](digests/2026/12/2026-12-26.md)
- [2026-12-25](digests/2026/12/2026-12-25.md)
- [2026-12-24](digests/2026/12/2026-12-24.md)
- [2026-12-23](digests/2026/12/2026-12-23.md)
- [2026-12-22](digests/2026/12/2026-12-22.md)
- [2026-12-21](digests/2026/12/2026-12-21.md)
- [2026-12-20](digests/2026/12/2026-12-20.md)
- [2026-12-19](digests/2026/12/2026-12-19.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
