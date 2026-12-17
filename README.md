# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-17)

- [DeepSeek-v4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/updates/) · ▲ 2358 · [1009 comments](https://news.ycombinator.com/item?id=50889013)
- [GPT-6.3 Astra is a beast at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) · ▲ 942 · [453 comments](https://news.ycombinator.com/item?id=50899404)
- [Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) · ▲ 622 · [297 comments](https://news.ycombinator.com/item?id=50921547)
- [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) · ▲ 606 · [179 comments](https://news.ycombinator.com/item?id=50911482)
- [Google to pay $1B, let schools opt out of AI mode in FTC settlement](https://www.reuters.com/business/google-pay-1-billion-let-schools-opt-out-ai-mode-ftc-settlement-2026-12-16/) · ▲ 548 · [220 comments](https://news.ycombinator.com/item?id=50921426)

### 🗂️ Last 14 days

- [2026-12-17](digests/2026/12/2026-12-17.md)
- [2026-12-16](digests/2026/12/2026-12-16.md)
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
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
