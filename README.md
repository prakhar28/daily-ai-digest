# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-09)

- [Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html) · ▲ 304 · [114 comments](https://news.ycombinator.com/item?id=50813672)
- [Copilot Fusion](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) · ▲ 191 · [117 comments](https://news.ycombinator.com/item?id=50811663)
- [Neural Deformable Optimizer: a learned iterative solver for cloth simulation](https://zhoujingyu.com/nedo/) · ▲ 171 · [23 comments](https://news.ycombinator.com/item?id=50803387)
- [OpenRouter has GPT-4 and GPT-3.5 endpoints but they go to GPT-4.1 mini/4o](https://bsky.app/profile/emollick.bsky.social/post/3n3wtotp3ps2d) · ▲ 154 · [74 comments](https://news.ycombinator.com/item?id=50779738)
- [Anthropic makes first payment in record £1.1B settlement](https://www.independent.co.uk/bulletin/news/harry-potter-bloomsbury-anthropic-lawsuit-b3098686.html) · ▲ 148 · [103 comments](https://news.ycombinator.com/item?id=50809692)

### 🗂️ Last 14 days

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
- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
