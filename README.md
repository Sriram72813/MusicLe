# MusicLe

Daily music challenges.

## Daily perfect pitch

`perfect-pitch.html` is a self-contained page (no build step, no dependencies beyond Google Fonts). Open it in a browser to play.

- 10 hard questions a day, the same for everyone on a given date, seeded from the local date.
- No reference note. Each sound can be heard twice. Answer by note name on a one-octave keyboard (keys `A W S E D F T G Y H U J`, `Space` to play).
- Question types: extreme-register sine, 0.1s piano blip, saw/square wave, top and bottom of an interval, middle voice of an inverted chord, note after a decoy tune, inharmonic bell, one note from a fast run, and a low piano rumble.
- All sounds are synthesized with the Web Audio API.
- Scoring: green is exact, gold is one semitone off. Results, streak and average are kept in `localStorage`, with a copyable result grid.
