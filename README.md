# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-11-29)

- [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) · ▲ 539 · [273 comments](https://news.ycombinator.com/item?id=50686688)
- [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/) · ▲ 318 · [98 comments](https://news.ycombinator.com/item?id=50676752)
- [Nvidia Seeded Pirated Books and Shared Them with Adobe, Authors Allege](https://torrentfreak.com/nvidia-seeded-pirated-books-and-shared-them-with-adobe-authors-allege/) · ▲ 213 · [58 comments](https://news.ycombinator.com/item?id=50689389)
- ["What's Claude's fursona?" and other questions](https://herecomesthemoon.net/2026/11/whats-claudes-fursona/) · ▲ 213 · [216 comments](https://news.ycombinator.com/item?id=50662933)
- [Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run](https://github.com/RiccardoSottini/AffrescoUI) · ▲ 141 · [95 comments](https://news.ycombinator.com/item?id=50677861)

### 🗂️ Last 14 days

- [2026-11-29](digests/2026/11/2026-11-29.md)
- [2026-11-28](digests/2026/11/2026-11-28.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
