# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**43** daily digests so far · snapshots: hn 33, github 34, arxiv 36

## Recent digests

- [2026-12-22](digests/2026/2026-12-22.md)
- [2026-12-21](digests/2026/2026-12-21.md)
- [2026-12-20](digests/2026/2026-12-20.md)
- [2026-12-19](digests/2026/2026-12-19.md)
- [2026-12-18](digests/2026/2026-12-18.md)
- [2026-12-17](digests/2026/2026-12-17.md)
- [2026-12-16](digests/2026/2026-12-16.md)
- [2026-12-15](digests/2026/2026-12-15.md)
- [2026-12-14](digests/2026/2026-12-14.md)
- [2026-12-13](digests/2026/2026-12-13.md)
- [2026-12-12](digests/2026/2026-12-12.md)
- [2026-12-11](digests/2026/2026-12-11.md)
- [2026-12-10](digests/2026/2026-12-10.md)
- [2026-12-09](digests/2026/2026-12-09.md)

## Trending on Hacker News this week

`anthropic` ×13 · `one` ×7 · `gemini` ×7 · `years` ×7 · `claude` ×7 · `tell` ×6 · `fall` ×6 · `year` ×6 · `now` ×6 · `video` ×6 · `linux` ×5 · `mistral` ×5 · `own` ×5 · `model` ×5 · `programming` ×5

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
