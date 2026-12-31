# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-31)

- [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) · ▲ 529 · [517 comments](https://news.ycombinator.com/item?id=51134890)
- [Every new Democrat in the House has campaign money from people at Anthropic](https://github.com/kevinnbass/anthropic-political-money-and-network/tree/main/figures/every_new_house_democrat_and_anthropic) · ▲ 291 · [169 comments](https://news.ycombinator.com/item?id=51137223)
- [Performance Prompts](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) · ▲ 286 · [50 comments](https://news.ycombinator.com/item?id=51131787)
- [OpenAI Lost More Money in 3 Months Than Anthropic Has in Its History](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) · ▲ 244 · [244 comments](https://news.ycombinator.com/item?id=51133791)
- ["Good Enough" Local Inference on Mac](https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) · ▲ 233 · [141 comments](https://news.ycombinator.com/item?id=51132881)

### 🗂️ Last 14 days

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
- [2026-12-18](digests/2026/12/2026-12-18.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
