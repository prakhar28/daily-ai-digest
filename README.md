# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-01)

- [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) · ▲ 592 · [308 comments](https://news.ycombinator.com/item?id=50707834)
- [CrowdGPT – A Collaboratively Trained AI](https://www.crowdgpt.net/) · ▲ 428 · [162 comments](https://news.ycombinator.com/item?id=50705136)
- [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) · ▲ 369 · [103 comments](https://news.ycombinator.com/item?id=50689389)
- [Four federal cases trace $974M in Nvidia chips and servers to China](https://ailately.com/articles/chip-smuggling-route-to-china) · ▲ 327 · [158 comments](https://news.ycombinator.com/item?id=50690625)
- [Nvidia reportedly cuts gaming GPU supply by another 20-30% for Q4](https://videocardz.com/newz/nvidia-reportedly-cuts-gaming-gpu-supply-by-another-20-30-for-q4) · ▲ 285 · [244 comments](https://news.ycombinator.com/item?id=50694304)

### 🗂️ Last 14 days

- [2026-12-01](digests/2026/12/2026-12-01.md)
- [2026-11-30](digests/2026/11/2026-11-30.md)
- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
