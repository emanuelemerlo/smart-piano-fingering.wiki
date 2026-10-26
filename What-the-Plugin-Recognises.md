# What the Plugin Recognises

The plugin first **reads the music**, then applies established piano technique, and only then chooses, among the musically acceptable fingerings, the most comfortable one for the chosen hand.

## Scales

- All 12 major and all 12 minor keys (harmonic, melodic and natural), both hands, ascending and descending, over one or more octaves, with the standard method-book fingerings.
  - C major, right hand: `1 2 3 1 2 3 4 1 2 3 1 2 3 4 5`
  - E♭ major, right hand starts on `3`; B major, left hand starts on `4`.
- Melodic minor: raised form going up, natural form coming down.
- A scale is recognised also when it starts on another degree, uses any rhythm, or sits inside a longer melody.
- The top note gets the outer finger (`… 4 5`) only if the line really turns there.
- When the key signature is available it helps to choose between keys with the same notes (a run from D to D in G major is fingered as G major).

## Other runs

- **Chromatic**: `3` on the black keys, thumb on the white keys, `2` on the second of two adjacent white keys.
- **Pentatonic**: groups of two and three fingers, thumb on white keys where possible.

## Five-finger positions

Figures within a fifth are played without moving the hand (neighbour notes, turns, Czerny-style patterns): C D C E D F E G → `1 2 1 3 2 4 3 5`.

## Arpeggios

- Major, minor, diminished and augmented triads, dominant and diminished sevenths, and their inversions, both hands.
- C major: right hand `1 2 3 1 2 3 5`, left hand `5 4 2 1 4 2 1`.
- Black-key arpeggios start as pianists do (D♭ major, right hand `2 1 2 4 1 2 4`).

## Chords

| Triad | Right hand | Left hand |
|---|---|---|
| Root position | 1-3-5 | 5-3-1 |
| First inversion | 1-2-5 | 5-3-1 |
| Second inversion | 1-3-5 | 5-2-1 |

Seventh chords, octaves and doubled triads also get their usual shapes. Each chord is chosen together with its neighbours, so a progression like I–IV–V7–I stays smooth. A repeated chord keeps its fingering.

## Broken chords

Alberti basses and similar accompaniments keep a stable hand shape (C-G-E-G → `5 1 3 1`) that follows the harmony when the chord changes.

## Repeated notes

- Fast repetitions change finger, usually towards the thumb (`4 3 2 1`, `3 2 1`, `2 1`); the weak fifth finger is avoided.
- Slow repetitions keep the same finger.
- A repeated-note **pedal** under or over another voice keeps one finger (a bass pedal is usually `5` throughout).

## Leaps

After a large jump the hand is repositioned, landing on the finger the following notes need.

## Held notes and several voices

- A finger holding a note is never used for another key while the note sounds, and no other finger passes over or under it.
- A key that comes back while the hand stays in place keeps its finger.
- **Unisons between voices** (same pitch, same moment) get a single fingering, written on the lowest voice.
- Tied notes are merged; tuplets are handled.

## Technique built in

- Thumb passages (thumb under 3 or 4) are the normal way to continue a line; crossings with 5 are avoided.
- Black keys depend on context: thumb and 5 stay off black keys in scales and lines, but are normal in chords and black-key arpeggios; 2, 3, 4 are always welcome on black keys.
- The fifth finger is kept for the outer notes of the hand.

## What the plugin does **not** read

- Slurs, dynamics and accents (the plugin API does not expose them reliably).
- The metronome tempo: "fast" and "slow" are judged in note values. Staccato is used when MuseScore exposes it.
- Grace notes are not fingered.
- Finger substitutions (such as `4-5` on a held note) are never written.

## Where to check the result first

- Places where teachers differ (e.g. second-inversion arpeggios, `1 2 4 5` or `1 2 3 5`): the plugin picks one.
- Short or ambiguous figures (a six-note scale fragment, a white-key run without a clear key).
- Polyphonic passages.

## Quality

The fingerings are checked against a reference set of more than 310 standard cases from piano method books (all scales in all keys and forms, chromatic scales, arpeggios and inversions, chords, repeated notes, black keys, leaps, held notes and combinations). Every case matches the standard fingering or an accepted variant. The plugin is also run inside MuseScore 4 on Windows, macOS and Linux.
