# daily-radar

A small bot that keeps a daily log of what is happening in tech: the Hacker News
front page, fast-rising new GitHub repositories, and fresh arXiv papers. Each run
picks a random subset of sources, so coverage varies from day to day.

**38** daily digests so far · snapshots: hn 28, github 29, arxiv 32

## Recent digests

- [2026-12-17](digests/2026/2026-12-17.md)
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

## Trending on Hacker News this week

`pdf` ×9 · `open` ×8 · `time` ×6 · `openai` ×6 · `memory` ×6 · `stop` ×6 · `live` ×6 · `linux` ×6 · `home` ×6 · `just` ×5 · `world` ×5 · `llm` ×5 · `ios` ×5 · `security` ×5 · `gemini` ×5

## How it works

`radar.py` (standard library only) is run by a scheduled GitHub Actions workflow
a few times a day. Tune sources and randomness in `config.json`.
Run it yourself with `python3 radar.py --force --no-commit`.
