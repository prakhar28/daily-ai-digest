# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-17)

- [I don't want your goddamn Claude output](https://news.ycombinator.com/item?id=50927814) · ▲ 1739 · [784 comments](https://news.ycombinator.com/item?id=50927814)
- [AI undermines decades of research on effective problem solving](https://www.fast.ai/posts/2026-12-09-problem-finding/) · ▲ 599 · [254 comments](https://news.ycombinator.com/item?id=50921804)
- [Opus5.5 safeguards trigger when asking about Huawei GPU and local models](https://news.ycombinator.com/item?id=50933107) · ▲ 567 · [279 comments](https://news.ycombinator.com/item?id=50933107)
- [Allstate has been attacked almost continuously by AI tools](https://www.allstate.com/serviceupdate) · ▲ 543 · [394 comments](https://news.ycombinator.com/item?id=50921788)
- [Show HN: I'm 80 and built a wisdom playground with AI](https://wisdomtable.ai/) · ▲ 451 · [130 comments](https://news.ycombinator.com/item?id=50927560)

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
