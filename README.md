# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**35** daily digests so far · snapshots: hn 26, github 27, arxiv 29

## Recent digests

- [2026-12-14](digests/2026/2026-12-14.md)
- [2026-12-13](digests/2026/2026-12-13.md)
- [2026-12-12](digests/2026/2026-12-12.md)
- [2026-12-11](digests/2026/2026-12-11.md)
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

## Trending on Hacker News this week

`pdf` ×10 · `open` ×9 · `linux` ×8 · `time` ×7 · `claude` ×7 · `p-256` ×6 · `rust` ×5 · `cryptography` ×5 · `where` ×5 · `models` ×5 · `home` ×5 · `lean` ×5 · `way` ×5 · `all` ×5 · `years` ×5

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
