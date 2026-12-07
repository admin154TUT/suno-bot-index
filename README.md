# Suno Bot Index

**19 of 20 Suno-related Telegram bots are reachable — checked 2026-12-07.**

A small dataset that nobody else publishes: which Telegram bots for Suno AI actually exist
and answer on their public page, with the date of the check. Updated automatically once a day.

- Raw data: [`data/bots.json`](data/bots.json)
- Page: https://admin154tut.github.io/bots-index.html

## Why

Lists of “best Suno bots” are copied between sites and rarely checked. Bots die, change names
or stop answering. This index records the public availability at a point in time.

## Method

1. Telegram Bot API `getChat` for the public handle — does the bot exist?
2. Public page `https://t.me/<handle>` — does it open?
3. Public description extracted from the page metadata.

A bot counts as reachable when both steps succeed. We do **not** message bots and do not test
download behaviour — only public availability.

## Fields

| Field | Meaning |
|---|---|
| `handle` | public username |
| `name` | title from the public page |
| `owner` | `ours` or `other` |
| `alive` | reachable on the check date |
| `checked` | date of the check (UTC) |
| `description` | public description text |

## Status

- Total: **20**
- Reachable: **19**
- Not answering: **1** — @mp3_suno_bot
- Username free / bot deleted: **1** — @mp3_suno_bot

Last check: 2026-12-07T15:26:44+00:00 UTC.

Independent project. Not affiliated with Suno AI. Descriptions belong to their bots.
