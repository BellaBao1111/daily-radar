# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**51** daily digests so far · snapshots: hn 39, github 40, arxiv 44

## Recent digests

- [2026-12-30](digests/2026/2026-12-30.md)
- [2026-12-29](digests/2026/2026-12-29.md)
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

## Trending on Hacker News this week

`now` ×6 · `windows` ×6 · `software` ×6 · `full` ×5 · `video` ×5 · `files` ×5 · `code` ×5 · `down` ×5 · `linux` ×5 · `model` ×5 · `christmas` ×5 · `compiler` ×4 · `anthropic` ×4 · `problem` ×4 · `live` ×4

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
