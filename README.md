# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**23** daily digests so far · snapshots: hn 16, github 17, arxiv 18

## Recent digests

- [2026-12-02](digests/2026/2026-12-02.md)
- [2026-12-01](digests/2026/2026-12-01.md)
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

## Trending on Hacker News this week

`one` ×5 · `language` ×4 · `help` ×4 · `cryptography` ×4 · `linux` ×4 · `nvidia` ×4 · `agent` ×4 · `all` ×4 · `google` ×4 · `understanding` ×3 · `advent` ×3 · `code` ×3 · `fast` ×3 · `python` ×3 · `server` ×3

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
