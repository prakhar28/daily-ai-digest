# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-02)

- [Anthropic suspended us in the busiest week of the year](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/) · ▲ 490 · [357 comments](https://news.ycombinator.com/item?id=50716345)
- [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) · ▲ 448 · [79 comments](https://news.ycombinator.com/item?id=50702171)
- [Claude 5-minute prompt cache vs GPT 30-minute cache: the cost of pauses](https://www.requesty.ai/blog/claude-5-minute-prompt-cache) · ▲ 447 · [198 comments](https://news.ycombinator.com/item?id=50717029)
- [Code-driven AI illustrations are more useful than images from image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) · ▲ 406 · [184 comments](https://news.ycombinator.com/item?id=50724017)
- [Objections to "AI"](https://eugenrochko.com/robots) · ▲ 383 · [530 comments](https://news.ycombinator.com/item?id=50729515)

### 🗂️ Last 14 days

- [2026-12-02](digests/2026/12/2026-12-02.md)
- [2026-12-01](digests/2026/12/2026-12-01.md)
- [2026-11-30](digests/2026/11/2026-11-30.md)
- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
