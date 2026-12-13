# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-13)

- [Dario Amodei wants to destroy open LLMs through the TRACE Act?](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) · ▲ 2082 · [1005 comments](https://news.ycombinator.com/item?id=50852005)
- [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) · ▲ 1720 · [970 comments](https://news.ycombinator.com/item?id=50857431)
- [Is your son an open source AI hacker?](https://trustmebrocertificateauthority.com/doc/cs/security/2026-12-10-treginaldgibbons-isyoursonanopensourceaihacker.html) · ▲ 1149 · [200 comments](https://news.ycombinator.com/item?id=50848787)
- [OpenFace – A permanent archive for open-source AI models](https://openface.co/) · ▲ 991 · [183 comments](https://news.ycombinator.com/item?id=50850418)
- [US govt and frontier AI labs plotting to kill off open-weight AI models?](https://twitter.com/franzbruckhoff/status/2130839147124519241) · ▲ 974 · [499 comments](https://news.ycombinator.com/item?id=50847856)

### 🗂️ Last 14 days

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
- [2026-12-01](digests/2026/12/2026-12-01.md)
- [2026-11-30](digests/2026/11/2026-11-30.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
