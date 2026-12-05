# Sight Read

A mobile sight reading trainer. Every read is a fresh, short piano piece composed for your level. You play it on an **on-screen keyboard** (like Jazz Bastard) while a **silent visual pulse** moves through the music in time. No MIDI keyboard and no sound needed.

- **Daily syllabus**: a session of 5 short reads (up to 4 bars) at your level each day. Two reads in a row at 85% or more move you up a level; two in a row under 60% move you down. Tomorrow starts where you finished.
- **40 levels**: the 10 kinds of piece from Practice Room's Sight Reading Academy generator (right hand in C position up to comping over chord symbols), each in 4 tempo steps.
- **Sight reading test**, in the spirit of Piano Marvel's SASR: pieces get harder two levels at a time, each is read once, and the test stops at the first read under 80%. The last level passed becomes your level. New players take it to find their level.
- **Two notes at most**: each hand plays one note at a time (the left hand keeps the bass note of a chord, the right hand the top note), so everything can be played with two thumbs.
- **Visual pulse**: an amber cursor glides through the score at the tempo, the current bar is highlighted, the beat lights flash on every beat, and a big count-in shows before bar 1. Optional: fade played bars, flash the screen edges, buzz (Android) or click on each beat.
- **One-octave keyboard**, made for a phone in portrait: a single row of 12 big keys, C to B, for every level. Each key stands for its note in every octave on both clefs, so the C key plays a treble C or a bass C, and one tap plays a note written in both hands at once. It trains reading note names off the staff rather than exact octaves.
- **Scoring**: a tap counts when it's the right note name within half a beat of the written note. Notes turn green (on the pulse), amber (a bit early or late) or red (missed); wrong keys lower the score.
- Key sounds are optional and off by default.
- Works offline once loaded, and can be added to the home screen.

## Run it

No build step. Serve the folder with any static server (for example `python3 -m http.server`) and open it on your phone.

To publish: **Settings → Pages → Deploy from a branch → `main` / root**.

## Files

- `index.html`, `styles.css`: layout, Jazz Bastard's look and keyboard.
- `generator.js`: graded piece generator, from Practice Room.
- `app.js`: engraving with OpenSheetMusicDisplay, the timing map and pulse, the keyboard and scoring, saved progress.
- `sw.js`, `manifest.json`, `icon.svg`: offline use and home-screen install.
