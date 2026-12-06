# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-06)

- [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) · ▲ 984 · [672 comments](https://news.ycombinator.com/item?id=50762585)
- [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) · ▲ 953 · [685 comments](https://news.ycombinator.com/item?id=50775641)
- [My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/) · ▲ 797 · [411 comments](https://news.ycombinator.com/item?id=50768834)
- [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) · ▲ 693 · [468 comments](https://news.ycombinator.com/item?id=50757517)
- [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/) · ▲ 613 · [349 comments](https://news.ycombinator.com/item?id=50760520)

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
