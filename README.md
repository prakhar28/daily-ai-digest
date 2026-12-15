# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-15)

- [Search smuggling: AI rigs its research to prove its point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) · ▲ 786 · [219 comments](https://news.ycombinator.com/item?id=50863065)
- [Wait till AI turns its attention to papers in the humanities and social sciences](https://twitter.com/paulg/status/2132515722815316160) · ▲ 283 · [445 comments](https://news.ycombinator.com/item?id=50894420)
- [DeepSeek v4.1 Flash 1214 after an hour of use](https://openrouter.ai/deepseek/deepseek-v4.1-flash-1214) · ▲ 184 · [74 comments](https://news.ycombinator.com/item?id=50890044)
- [LLM Memory Calculator](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/) · ▲ 145 · [27 comments](https://news.ycombinator.com/item?id=50891904)
- [Verification of the Alpöge–Anonymous–Claude Lean Proofs](https://math.mit.edu/~drew/alpoge-anon-claude/index.html) · ▲ 141 · [127 comments](https://news.ycombinator.com/item?id=50899093)

### 🗂️ Last 14 days

- [2026-12-15](digests/2026/12/2026-12-15.md)
- [2026-12-14](digests/2026/12/2026-12-14.md)
- [2026-12-13](digests/2026/12/2026-12-13.md)
- [2026-12-12](digests/2026/12/2026-12-12.md)
- [2026-12-11](digests/2026/12/2026-12-11.md)
- [2026-12-10](digests/2026/12/2026-12-10.md)
- [2026-12-09](digests/2026/12/2026-12-09.md)
- [2026-12-08](digests/2026/12/2026-12-08.md)
- [2026-12-07](digests/2026/12/2026-12-07.md)
- [2026-12-06](digests/2026/12/2026-12-06.md)
- [2026-12-05](digests/2026/12/2026-12-05.md)
- [2026-12-04](digests/2026/12/2026-12-04.md)
- [2026-12-03](digests/2026/12/2026-12-03.md)
- [2026-12-02](digests/2026/12/2026-12-02.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
