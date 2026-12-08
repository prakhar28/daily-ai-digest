# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-08)

- [Opus 5.5 quietly changed business instructions in 42.8% of enterprise prompts](https://twitter.com/rohanpaul_ai/status/2128994665320079536) · ▲ 307 · [133 comments](https://news.ycombinator.com/item?id=50788570)
- [Ask HN: Is AI "Skill" Irrelevant?](https://news.ycombinator.com/item?id=50796504) · ▲ 305 · [273 comments](https://news.ycombinator.com/item?id=50796504)
- [Stanford Lecture: Dr. Don Knuth – Claude and the Art of Computer Programming](https://www.youtube.com/watch?v=-1AajkwngqM) · ▲ 263 · [88 comments](https://news.ycombinator.com/item?id=50755200)
- [What AI math is like: a look into the sub-n-log-n multiplication algorithm](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html) · ▲ 245 · [99 comments](https://news.ycombinator.com/item?id=50792109)
- [Sovereign Agents: The Pathway to Irreversible Loss of Control](https://www.cnas.org/publications/reports/sovereign-agents) · ▲ 151 · [125 comments](https://news.ycombinator.com/item?id=50790538)

### 🗂️ Last 14 days

- [2026-12-08](digests/2026/12/2026-12-08.md)
- [2026-12-07](digests/2026/12/2026-12-07.md)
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
