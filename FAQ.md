# FAQ

**Is the plugin free?**
Yes. It is free software, released under the GNU GPL v3.0.

**Which MuseScore versions are supported?**
MuseScore 4, tested on Windows, macOS and Linux. MuseScore 3 may work but is not tested.

**Will it overwrite my fingerings?**
Not with **Keep existing fingerings** on: they are kept and used as anchors. With it off, only plain numbers `1`–`5` are replaced; other fingering texts are never touched.

**Can I undo it?**
Yes, with a single `Ctrl+Z` / `Cmd+Z`.

**Does the hand profile change the scale fingerings?**
No. Standard scale and arpeggio fingerings are the same for every hand. The profile changes how wide chords can be and how much each stretch costs.

**Does it take tempo, slurs or dynamics into account?**
No. Speed is judged in note values; slurs, dynamics and accents are not read. Staccato is used when MuseScore exposes it.

**Does it write finger substitutions (e.g. 4-5 on a held note)?**
No.

**Does it finger grace notes?**
No.

**Can it finger organ, harpsichord or keyboard parts?**
Yes: any pitched staff can be chosen. The fingering follows piano technique.

**Why did it choose fingering A when my method book says B?**
Some passages have more than one accepted fingering, and the plugin picks one. Write your preferred finger on the first note and run it again with **Keep existing fingerings** on. If you think the plugin's choice is wrong, [[report it|Reporting a Fingering]].

**Why does it write a number only on the first of several repeated notes?**
Because **Repeated notes: write the finger only when it changes** is on (default). Untick it to number every note.

**Does it work on a selection across both hands?**
Yes: select the bars on both staves and tick **Selection only**.

**Is any data sent anywhere?**
No. The plugin runs entirely inside MuseScore, on your computer.

**How can I help?**
Report unnatural fingerings, correct a translation, or contribute code: see [CONTRIBUTING.md](https://github.com/emanuelemerlo/smart-piano-fingering/blob/main/CONTRIBUTING.md).
