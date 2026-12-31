# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-31)

- [Claude Opus 5.6 silently sabotaged project over its own ethical judgments](https://twitter.com/GeorgeLubaretsi/status/2138044288638337072) · ▲ 1417 · [606 comments](https://news.ycombinator.com/item?id=51114459)
- [Removing a fraud prevention test from Claude](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) · ▲ 1130 · [793 comments](https://news.ycombinator.com/item?id=51097445)
- [How LLMs work, an intuitive and visual guide](https://www.jonathanlhuang.com/llms/) · ▲ 1114 · [234 comments](https://news.ycombinator.com/item?id=51120884)
- [I'm starting to feel like I need a lawyer present when talking to Claude](https://twitter.com/dennisivy11/status/2137618379943084101) · ▲ 1040 · [452 comments](https://news.ycombinator.com/item?id=51104148)
- [Shrooms.md – recreational drugs for your agent](https://github.com/xraymemory/shrooms.md) · ▲ 691 · [187 comments](https://news.ycombinator.com/item?id=51120843)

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
