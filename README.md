# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-25)

- [Inference Cooperative](https://docs.inference.coop/) · ▲ 235 · [92 comments](https://news.ycombinator.com/item?id=51050669)
- [Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?](https://news.ycombinator.com/item?id=51050528) · ▲ 220 · [155 comments](https://news.ycombinator.com/item?id=51050528)
- [Firecracker vs. GVisor for AI Agent Sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes) · ▲ 217 · [108 comments](https://news.ycombinator.com/item?id=51028083)
- [Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails](https://twitter.com/_sholtodouglas/status/2136543791209455758) · ▲ 89 · [72 comments](https://news.ycombinator.com/item?id=51053188)
- [The Grug Brained AI-Developer: An LLM Appendix (2025)](https://blog.remote-mcp.com/p/the-grug-brained-ai-developer-an-e3a) · ▲ 65 · [12 comments](https://news.ycombinator.com/item?id=51050198)

### 🗂️ Last 14 days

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
- [2026-12-13](digests/2026/12/2026-12-13.md)
- [2026-12-12](digests/2026/12/2026-12-12.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
