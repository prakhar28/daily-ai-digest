# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2027-01-01)

- [How LLMs work, an intuitive and visual guide](https://www.jonathanlhuang.com/llms/) · ▲ 1128 · [238 comments](https://news.ycombinator.com/item?id=51120884)
- [Shrooms.md – recreational drugs for your agent](https://github.com/xraymemory/shrooms.md) · ▲ 703 · [189 comments](https://news.ycombinator.com/item?id=51120843)
- [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) · ▲ 697 · [542 comments](https://news.ycombinator.com/item?id=51134890)
- [SpaceX used Anthropic AI to train Grok](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) · ▲ 560 · [445 comments](https://news.ycombinator.com/item?id=51121955)
- [Sri Lankan 'academy' trains hundreds to flood Britain with AI-generated hate](https://www.tamilguardian.com/content/sri-lankan-academy-continues-training-hundreds-spread-racist-ai-content-britain-despite) · ▲ 499 · [512 comments](https://news.ycombinator.com/item?id=51130327)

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
