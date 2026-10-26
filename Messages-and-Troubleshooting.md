# Messages and Troubleshooting

## Messages in the dialog

| Message | Meaning | What to do |
|---|---|---|
| *Done: N fingerings inserted (undo with Ctrl+Z).* | Finished. | Review the score. One `Ctrl+Z` / `Cmd+Z` removes everything. |
| *N note(s) with custom fingerings left untouched.* | With **Keep existing fingerings** off, notes with text other than a plain `1`–`5` (e.g. `1-2`) were not changed. | Delete those texts by hand if you want them recalculated. |
| *N place(s) could not satisfy every physical constraint (existing fingering, held note or chord too wide): please check them.* | Somewhere the score asks for something the chosen hand cannot do: an impossible existing fingering, a chord wider than the hand, a held note whose finger is needed elsewhere. | Check those places; try a larger hand profile, or change your own fingerings there. |
| *No open score found.* | No score is open. | Open a score, then run the plugin. |
| *No range selection found.* | **Selection only** is on but there is no range selection. | Select bars in the score (click, then Shift+click) before opening the plugin, or untick **Selection only**. |
| *Nothing to do (staff N is outside the selection).* | With **Selection only**, a hand's staff is not in the selected staves. | Extend the selection to that staff, or ignore it if you wanted only the other hand. |
| *Nothing to do (staff N is a percussion staff).* | Percussion staves are never fingered. | Choose the piano staves. |
| *No notes found.* | The chosen staves (or the selection) contain no notes to finger. | Check the staff numbers and the selection. |
| *Stopped. Nothing was written.* | You pressed **Stop**. | Nothing to undo. |
| *Error: …* | Unexpected error. | Please [report it](https://github.com/emanuelemerlo/smart-piano-fingering/issues/new?template=bug_report.yml) with the full message, the plugin version, MuseScore version and OS. |

## Common problems

### The plugin is not listed

- Check that `smart-piano-fingering.qml` and `smart-piano-fingering.png` are **together** inside the plugins folder shown in **Preferences → General → Folders → Plugins**.
- Restart MuseScore, then enable the plugin in **Home → Plugins**.
- In MuseScore 4 it is in the **Plugins** menu under **Composing/arranging tools**.
- Still missing? Look at MuseScore's log for QML errors and open a bug report.

### The plugin appears twice

You have two copies (an old and a new version) in the plugins folder. Remove the old one and restart MuseScore.

### "Selection only" is greyed out

It is enabled only when there is a **range selection** (a blue rectangle over bars) when the plugin opens. A single selected note is not a range. Close the dialog, select the bars, open it again.

### The wrong staves were fingered

Staves are counted from the top of the score, starting at 1, including vocal and instrumental staves. See [[How-To Guides#finger-the-piano-part-of-an-ensemble-or-vocal-score]].

### Some notes have no fingering

- Grace notes are never fingered.
- With **Repeated notes: write the finger only when it changes** on, a key repeated with the same finger is numbered only once.
- A unison between voices has one number only, on the lowest voice.
- With **Keep existing fingerings** on, notes that already had a fingering keep it.

### The fingering is too stretched (or too cramped)

Choose a profile closer to the real hand: a smaller one avoids stretches, a larger one allows them. See [[How-To Guides#measure-your-hand]].

### The calculation is slow

Long scores can take a few seconds. The progress bar shows how far it is. To work faster, finger a section at a time with **Selection only**.

### The dialog colours do not match MuseScore's theme

The dialog uses the system colour palette, which can differ from MuseScore's light/dark theme. This is expected.

### The dialog is in the wrong language

It follows MuseScore's interface language, read at start-up: restart MuseScore after changing the language.

### A fingering looks unnatural

See [[Reporting a Fingering]].
