# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**49** daily digests so far · snapshots: hn 37, github 38, arxiv 42

## Recent digests

- [2026-12-28](digests/2026/2026-12-28.md)
- [2026-12-27](digests/2026/2026-12-27.md)
- [2026-12-26](digests/2026/2026-12-26.md)
- [2026-12-25](digests/2026/2026-12-25.md)
- [2026-12-24](digests/2026/2026-12-24.md)
- [2026-12-23](digests/2026/2026-12-23.md)
- [2026-12-22](digests/2026/2026-12-22.md)
- [2026-12-21](digests/2026/2026-12-21.md)
- [2026-12-20](digests/2026/2026-12-20.md)
- [2026-12-19](digests/2026/2026-12-19.md)
- [2026-12-18](digests/2026/2026-12-18.md)
- [2026-12-17](digests/2026/2026-12-17.md)
- [2026-12-16](digests/2026/2026-12-16.md)
- [2026-12-15](digests/2026/2026-12-15.md)

## Trending on Hacker News this week

`software` ×7 · `model` ×7 · `down` ×6 · `christmas` ×6 · `models` ×6 · `one` ×6 · `tell` ×6 · `windows` ×5 · `anthropic` ×5 · `frontier` ×5 · `opus` ×5 · `code` ×4 · `linux` ×4 · `game` ×4 · `open` ×4

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
