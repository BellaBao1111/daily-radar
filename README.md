# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**21** daily digests so far · snapshots: hn 14, github 15, arxiv 17

## Recent digests

- [2026-11-30](digests/2026/2026-11-30.md)
- [2026-11-29](digests/2026/2026-11-29.md)
- [2026-11-28](digests/2026/2026-11-28.md)
- [2026-11-27](digests/2026/2026-11-27.md)
- [2026-11-26](digests/2026/2026-11-26.md)
- [2026-11-25](digests/2026/2026-11-25.md)
- [2026-11-24](digests/2026/2026-11-24.md)
- [2026-11-23](digests/2026/2026-11-23.md)
- [2026-11-22](digests/2026/2026-11-22.md)
- [2026-11-21](digests/2026/2026-11-21.md)
- [2026-11-20](digests/2026/2026-11-20.md)
- [2026-11-19](digests/2026/2026-11-19.md)
- [2026-11-18](digests/2026/2026-11-18.md)
- [2026-11-17](digests/2026/2026-11-17.md)

## Trending on Hacker News this week

`one` ×6 · `google` ×5 · `nvidia` ×5 · `anthropic` ×5 · `security` ×5 · `shit` ×5 · `running` ×4 · `over` ×4 · `all` ×4 · `own` ×4 · `agent` ×4 · `servers` ×4 · `without` ×4 · `send` ×4 · `first` ×4

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
