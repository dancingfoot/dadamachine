# DaDaMachine

A collective-poem art installation by **Dancingfoot**.

Visitors read the poem on the board/projection and add their own phrase,
continuing what the previous person wrote — everybody builds up the poem.
Phrases are meshed in different newspaper cut-out fonts, mainly black and
red on newsprint, after the Dada practice of cutting words from newspapers
and letting chance order them (Tristan Tzara, 1920).

A probability algorithm swaps half of a phrase, or a single word, with
another phrase — reciprocally, so both lines change — and even a logical
phrase comes out more abstract, more crazy. Nonsense and randomness,
as Dada intended.

The output can be saved as a picture, printed nicely, and taken or bought
as art pieces.

**Live:** https://dancingfoot.github.io/dadamachine/

## Try it

Open `index.html` in a browser, or use the live site above.
No build step, no dependencies, one single file. The poem, the pieces
and the settings are kept in the browser (`localStorage`).

## What it does

- Newsprint wall of torn cut-out scraps in meshed newspaper fonts,
  black and red, seeded with Tzara's 1920 recipe as a clearly labelled
  **test poem** on first run; a few letters here and there are cut
  from bigger headlines and appear larger
- **Start a new poem** button: clears the wall to an empty poem
  (offers to keep the current one as a piece first)
- Booth: write a phrase, optional signature, chance slider
  (probability of the swap, default 55%)
- Probability swap: half the phrase or a single word, swapped
  reciprocally with a line already in the poem
- Tap any line to see what its author actually wrote, and the signature
- Save as a square picture PNG, or a print-ready A4 PNG at 300 dpi
- Prints area: every kept piece as a thumbnail, and **all pieces
  appear in the print preview** below, each with its own
  send-to-print (A4) / square / open / delete buttons; pieces can be
  re-opened and put back on the wall
- Second screen button (prominent, opens a new window, `?screen=2`):
  only the poem/output — no line numbers, nothing to write on,
  clean centre — for a projector/second monitor, updating live
- Project mode: big display view in the same window
- Keeper tools: shake the bag (several swaps at once), restore
  originals, cut a line, reload the Tzara test poem

## History

First version made in Pure Data, around 2011–2013 (patch lost).
Concept document: *DaDaMaChiNe*, 2013. This web version: 2026.

## To do / ideas

- [ ] Booth mode (screen + keyboard, kiosk, auto-reset)
- [ ] Shared poem between devices (server / QR code to write by phone)
- [ ] Sound: read the poem aloud, sound-poem style
- [ ] Print straight to a receipt/thermal printer in the booth

## Shared poem (database)

The GitHub Pages version now talks to a free Supabase database
(project `dadamachine`, West EU), so every visitor reads and writes the
same shared poem and the same kept pieces — like the Muse Space version.
The publishable key in `index.html` is designed to be public in a web page.
`localStorage` remains only as an offline cache/fallback. The page polls
the database every few seconds, so the second screen (`?screen=2`) updates
live as people write.
