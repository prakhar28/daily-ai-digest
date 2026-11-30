# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-11-30)

- [AI made self-hosting fun again](https://janlukas.blog/posts/ai-self-hosting) · ▲ 1160 · [550 comments](https://news.ycombinator.com/item?id=50660180)
- [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html) · ▲ 982 · [391 comments](https://news.ycombinator.com/item?id=50676390)
- [Claude sabotaging ML research tasks?](https://twitter.com/RealAstropulse/status/2126119408997466389) · ▲ 813 · [343 comments](https://news.ycombinator.com/item?id=50664325)
- [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) · ▲ 582 · [291 comments](https://news.ycombinator.com/item?id=50686688)
- [GPT 6.2 Astra Solves a Historical Mystery](https://generativehistory.substack.com/p/gpt-62-astra-solves-a-historical) · ▲ 544 · [343 comments](https://news.ycombinator.com/item?id=50643158)

### 🗂️ Last 14 days

- [2026-11-30](digests/2026/11/2026-11-30.md)
- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
