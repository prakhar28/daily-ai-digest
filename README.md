# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-01)

- [Homomorphic encrypted Llama 3.1 8B at 1.7 tokens per second](https://bel.belfortlabs.com/) · ▲ 187 · [79 comments](https://news.ycombinator.com/item?id=50707490)
- [Hetzner Inference API](https://www.hetzner.com/ai/inference-api/) · ▲ 148 · [47 comments](https://news.ycombinator.com/item?id=50712416)
- [Open-source, GPU-first EM simulation and automated meshing for KiCad](https://github.com/0xSufi/fieldforge) · ▲ 100 · [16 comments](https://news.ycombinator.com/item?id=50698780)
- [Compare AI models side by side in a spreadsheet format](https://gentable.ai/) · ▲ 48 · [12 comments](https://news.ycombinator.com/item?id=50703208)
- ["Yesterday, OpenRouter users spent more on models from Google than Anthropic"](https://twitter.com/OpenRouter/status/2127441848339988867) · ▲ 44 · [16 comments](https://news.ycombinator.com/item?id=50704827)

### 🗂️ Last 14 days

- [2026-12-01](digests/2026/12/2026-12-01.md)
- [2026-11-30](digests/2026/11/2026-11-30.md)
- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
