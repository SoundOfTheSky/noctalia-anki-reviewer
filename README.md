![Anki Reviewer panel](anki-reviewer/thumbnail.webp)

# Anki Reviewer for Noctalia

Review your Anki cards from the Noctalia bar. The current card is always
visible as a constant reminder, and clicking it opens a small panel where
you can reveal the answer and grade the card — without opening Anki's
reviewer.

![License](https://img.shields.io/badge/license-MIT-blue)

## Features

- **Always-on card in the bar** — shows the front of the next due card,
  rendered from a template you define, e.g. `<DeckName>: <Kanji>`.
- **Two-step review panel** — front first, one big **Show answer**
  button, then the back with **Wrong / Hard / Good / Easy**, plus
  **Bury** and **Suspend**.
- **Your queue, your rules** — review only the decks you choose, in
  priority order or mixed together. Daily new/review limits from your
  deck options are respected, and learning cards only appear when their
  step is actually due.
- **Plain text rendering** — HTML, markdown, images, `[sound:...]` tags
  and furigana readings are stripped from fields before display.
- **No GUI automation** — talks to Anki through AnkiConnect's
  programmatic API. Anki's reviewer never needs to be open.

## Requirements

- [Noctalia](https://noctalia.dev) with plugin API 42 or newer
- [Anki](https://apps.ankiweb.net) desktop, running (minimized is fine)
- [AnkiConnect](https://ankiweb.net/shared/info/2055492159) add-on
  (code `2055492159`: Tools → Add-ons → Get Add-ons, then restart Anki)

## Installation

Add this repository as a plugin source and enable the plugin:

```sh
noctalia msg plugins source add anki-reviewer git https://github.com/SoundOfTheSky/noctalia-anki-reviewer
noctalia msg plugins enable soundofthesky/anki-reviewer
```

Or in the GUI: **Settings → Plugins → Add source**, choose **Git**,
name it `anki-reviewer`, paste the repository URL, then enable
**Anki Reviewer** in the discovered plugins.

Then add the **Anki Reviewer** widget to your bar
(Settings → Bar → add widget).

## Setup

Open **Settings → Plugins → Anki Reviewer** (gear icon) and set:

1. **Decks** — the decks to review, in priority order. Subdecks are
   included automatically. Example: `Kanji`, then `Words` reviews all
   due kanji before any words.
2. **Front format** — what the bar and the panel show first.
   `<FieldName>` inserts a note field, `<DeckName>` the deck name.
   A field your note type doesn't have renders as nothing, so
   `<DeckName>: <Kanji><Expression>` shows whichever exists.
3. **Back format** — shown after **Show answer**, same syntax.
   Example: `<DeckName>: <Meaning>`.

That's it. If the bar says "Anki offline", Anki isn't running or
AnkiConnect isn't installed.

## Usage

Click the card in the bar:

- **Show answer** reveals the back.
- **Wrong / Hard / Good / Easy** grade the card and move to the next.
- **Suspend** suspends the card in Anki.
- **Bury** hides the card until tomorrow. Note: AnkiConnect has no bury
  action, so burying is local to this plugin — the card stays due in
  Anki's own reviewer and on other devices until tomorrow.

## Configuration

| Setting | Default | Description |
| --- | --- | --- |
| Decks | — | Decks to review, in priority order (subdecks included) |
| Queue order | Deck priority | Finish one deck before the next, or mix decks round-robin |
| Include new cards | on | Also serve new cards, within the daily limit |
| Respect daily limits | on | Cap reviews/new cards at each deck's remaining daily limit |
| Front format | `<DeckName>: <Kanji><Expression>` | Template for the card front |
| Back format | `<DeckName>: <Meaning>` | Template for the card back |
| Custom query | — | Advanced: raw Anki search query replacing the deck list (limits not applied) |
| Poll interval | 15 s | How often to refresh the queue |
| Idle text | `No reviews` | Bar text when nothing is due |
| AnkiConnect URL | `http://127.0.0.1:8765` | Advanced |
| AnkiConnect API key | — | Advanced, if you set one in AnkiConnect |

## Notes

- Anki must be running for the plugin to work — AnkiConnect lives
  inside Anki. Autostarting Anki minimized works well.
- Grading goes through Anki's scheduler, so intervals, learning steps
  and FSRS behave exactly as in Anki itself.
- If you review the same card in Anki's GUI at the same time, the
  plugin notices and moves on instead of grading the wrong card.

## License

MIT
