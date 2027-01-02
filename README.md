# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**53** daily digests so far · snapshots: hn 41, github 42, arxiv 46

## Recent digests

- [2027-01-01](digests/2027/2027-01-01.md)
- [2026-12-31](digests/2026/2026-12-31.md)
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

## Trending on Hacker News this week

`video` ×7 · `now` ×6 · `down` ×6 · `windows` ×5 · `linux` ×4 · `model` ×4 · `software` ×4 · `they` ×4 · `did` ×3 · `radio` ×3 · `claude` ×3 · `engineer` ×3 · `full` ×3 · `distance` ×3 · `algorithm` ×3

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
