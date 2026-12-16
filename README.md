# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**37** daily digests so far · snapshots: hn 28, github 29, arxiv 31

## Recent digests

- [2026-12-16](digests/2026/2026-12-16.md)
- [2026-12-15](digests/2026/2026-12-15.md)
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

## Trending on Hacker News this week

`open` ×11 · `pdf` ×11 · `live` ×8 · `linux` ×8 · `time` ×7 · `memory` ×7 · `code` ×7 · `ios` ×6 · `gemini` ×6 · `source` ×6 · `openai` ×6 · `system` ×6 · `claude` ×6 · `stop` ×6 · `home` ×6

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
