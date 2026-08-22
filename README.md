# MeetStream AI

**MeetStream AI connects agents directly to live video calls through a unified API so they can listen, speak, and take action. Bring AI into every meeting.**

This repository holds the MeetStream AI marketing site. `index.html` is the landing page — a single self-contained file with no build step and no runtime dependencies beyond a Google Fonts stylesheet.

## What's on the page

| Section | Content |
| --- | --- |
| Hero | Positioning statement and primary calls to action |
| Live console | An animated walkthrough of an agent joining a call, transcribing it, replying aloud, and firing three tool calls |
| Signal chain | Listen → speak → act, the three capabilities an agent needs in a meeting |
| Coverage | Platform support matrix (Zoom, Google Meet, Teams, Webex, SIP, browser fallback) |
| Quickstart | A ten-line Node example that joins a call and speaks into it |
| Specs | Latency, language, reliability, and compliance figures |

## Running it

Open `index.html` in a browser, or serve the directory:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Design notes

- **Type** — Archivo at width axis 118 for display, IBM Plex Sans for body copy, IBM Plex Mono for readouts and labels.
- **Color** — a cool paper ground with broadcast tally red as the only accent. The red is semantic: it marks the AI agent wherever it appears, so you can tell at a glance which voice in the transcript is the machine.
- **Themes** — light and dark are both defined at the token level, covering explicit `data-theme` choices and the `prefers-color-scheme` default.
- **Motion** — the hero console plays one scripted ten-second sequence when it scrolls into view, with a replay control. Under `prefers-reduced-motion` it renders its finished state immediately.

The figures on the page (latency, uptime, language count) are placeholder marketing copy, not measured values.
