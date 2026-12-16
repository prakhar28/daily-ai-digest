# 🗞️ Daily AI & Tech Digest

A small automated pipeline that curates the most-discussed **AI / LLM** and tech stories from Hacker News up to three times a day.

- ⏰ A GitHub Actions cron job runs a **morning** edition every day, plus **midday** and **evening** editions on some days
- 🧠 A keyword classifier splits stories into *AI & LLMs* and *Also trending in tech*
- ♻️ Each edition skips anything already listed earlier that day, so every run adds something new
- 📁 Each day is saved as a Markdown file under [`digests/`](digests)

Built with plain Python (stdlib only) and GitHub Actions. It's the data-collection side of **Byte**, a "useful scrolling" app I'm building that serves bite-sized AI news cards instead of a social feed.

<!--DIGEST:START-->
### 🔥 Today's highlights (2026-12-16)

- [Jensen Huang Admitted Sex With More Foreign Women, Prompting Concerns](https://www.nytimes.com/2026/12/15/us/politics/nvidia-chief-affairs-testimony.html) · ▲ 104 · [69 comments](https://news.ycombinator.com/item?id=50912915)
- [Browser in the Agent API](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api) · ▲ 91 · [57 comments](https://news.ycombinator.com/item?id=50905922)
- [Launch HN: AgentJam (YC W25) – Allow your agent to speak to any agent on the web](https://news.ycombinator.com/item?id=50891739) · ▲ 83 · [45 comments](https://news.ycombinator.com/item?id=50891739)
- [Generating Images Without Neural Networks: A Probabilistic Approach](https://medium.com/@sofiane.beloucif.contact/generating-images-without-neural-networks-a-probabilistic-approach-3a4ed5771a69) · ▲ 72 · [6 comments](https://news.ycombinator.com/item?id=50855993)
- [The Five Boxing Wizards Jump Quickly (open source AI writing detection)](https://www.argmin.net/p/the-five-boxing-wizards-jump-quickly) · ▲ 70 · [52 comments](https://news.ycombinator.com/item?id=50865383)

### 🗂️ Last 14 days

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
- [2026-12-03](digests/2026/12/2026-12-03.md)
<!--DIGEST:END-->

---

**Run it locally:** `python scripts/digest.py` (use `EDITION=evening` to force an edition)
