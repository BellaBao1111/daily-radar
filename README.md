# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**25** daily digests so far · snapshots: hn 18, github 19, arxiv 20

## Recent digests

- [2026-12-04](digests/2026/2026-12-04.md)
- [2026-12-03](digests/2026/2026-12-03.md)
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

## Trending on Hacker News this week

`post-quantum` ×10 · `model` ×8 · `their` ×5 · `open-weight` ×5 · `now` ×5 · `quantum` ×5 · `agent` ×5 · `cryptography` ×5 · `all` ×5 · `linux` ×5 · `models` ×4 · `open` ×4 · `software` ×4 · `google` ×4 · `nsa` ×4

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
