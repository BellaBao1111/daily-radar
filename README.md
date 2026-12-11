# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**31** daily digests so far · snapshots: hn 22, github 23, arxiv 25

## Recent digests

- [2026-12-10](digests/2026/2026-12-10.md)
- [2026-12-09](digests/2026/2026-12-09.md)
- [2026-12-08](digests/2026/2026-12-08.md)
- [2026-12-07](digests/2026/2026-12-07.md)
- [2026-12-06](digests/2026/2026-12-06.md)
- [2026-12-05](digests/2026/2026-12-05.md)
- [2026-12-04](digests/2026/2026-12-04.md)
- [2026-12-03](digests/2026/2026-12-03.md)
- [2026-12-02](digests/2026/2026-12-02.md)
- [2026-12-01](digests/2026/2026-12-01.md)
- [2026-11-30](digests/2026/2026-11-30.md)
- [2026-11-29](digests/2026/2026-11-29.md)
- [2026-11-28](digests/2026/2026-11-28.md)
- [2026-11-27](digests/2026/2026-11-27.md)

## Trending on Hacker News this week

`claude` ×8 · `model` ×7 · `open` ×6 · `linux` ×6 · `code` ×5 · `source` ×5 · `open-weight` ×5 · `p-256` ×5 · `post-quantum` ×5 · `llm` ×5 · `time` ×4 · `rust` ×4 · `models` ×4 · `pdf` ×4 · `mac` ×4

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
