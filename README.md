# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-06)

- [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) · ▲ 510 · [158 comments](https://news.ycombinator.com/item?id=50779419)
- [LLM UI Smells and How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) · ▲ 497 · [234 comments](https://news.ycombinator.com/item?id=50783703)
- [OpenSSH adds support for composite ML-DSA 87 / ECDSA p384](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) · ▲ 387 · [137 comments](https://news.ycombinator.com/item?id=50781297)
- [OpenAI's CFO reveals "$3B ad run rate" was annualized off one day](https://twitter.com/ns123abc/status/2128911006709457268) · ▲ 319 · [174 comments](https://news.ycombinator.com/item?id=50784182)
- [I gave Claude a $100 drone and some instructions](https://oleksgorpynich.com/blog/claude-drone) · ▲ 312 · [118 comments](https://news.ycombinator.com/item?id=50778976)

### 🗂️ Last 14 days

- [2026-12-06](digests/2026/12/2026-12-06.md)
- [2026-12-05](digests/2026/12/2026-12-05.md)
- [2026-12-04](digests/2026/12/2026-12-04.md)
- [2026-12-03](digests/2026/12/2026-12-03.md)
- [2026-12-02](digests/2026/12/2026-12-02.md)
- [2026-12-01](digests/2026/12/2026-12-01.md)
- [2026-11-30](digests/2026/11/2026-11-30.md)
- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
