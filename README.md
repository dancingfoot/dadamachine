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
  black and red, seeded with Tzara's 1920 recipe on first run
- Booth: write a phrase, optional signature, chance slider
  (probability of the swap, default 55%)
- Probability swap: half the phrase or a single word, swapped
  reciprocally with a line already in the poem
- Tap any line to see what its author actually wrote, and the signature
- Save as a square picture PNG, or a print-ready A4 PNG at 300 dpi
- Pieces: keep snapshots of the poem, re-open them, put them back
  on the wall
- Project mode: big display view for a second screen/projection,
  updating as people write (also across browser tabs)
- Keeper tools: shake the bag (several swaps at once), restore
  originals, cut a line, fresh sheet

## History

First version made in Pure Data, around 2011–2013 (patch lost).
Concept document: *DaDaMaChiNe*, 2013. This web version: 2026.

## To do / ideas

- [ ] Booth mode (screen + keyboard, kiosk, auto-reset)
- [ ] Shared poem between devices (server / QR code to write by phone)
- [ ] Sound: read the poem aloud, sound-poem style
- [ ] Print straight to a receipt/thermal printer in the booth
