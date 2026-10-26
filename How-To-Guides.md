# How-To Guides

Short recipes for common tasks. For the meaning of each option see [[Dialog Reference]].

- [Measure your hand](#measure-your-hand)
- [Finger only part of a score](#finger-only-part-of-a-score)
- [Build the fingering around your own choices](#build-the-fingering-around-your-own-choices)
- [Replace an old fingering](#replace-an-old-fingering)
- [Finger only one hand](#finger-only-one-hand)
- [Finger the piano part of an ensemble or vocal score](#finger-the-piano-part-of-an-ensemble-or-vocal-score)
- [Finger for a child or a student](#finger-for-a-child-or-a-student)
- [Number every repeated note](#number-every-repeated-note)
- [Undo the plugin](#undo-the-plugin)
- [Remove all fingerings written by the plugin later on](#remove-all-fingerings-written-by-the-plugin-later-on)
- [Change the language of the dialog](#change-the-language-of-the-dialog)

---

## Measure your hand

1. Put your hand flat on a table and spread it as far as you can.
2. Measure the distance from the tip of the **thumb** to the tip of the **little finger**, in centimetres.
3. Choose the closest profile in **Hand**, or choose **Custom...** and type the measurement.

As a reference, the average span of adult pianists is about 22.6 cm for men and 20.1 cm for women. If you are not sure, start with the default *Woman (20 cm)*, or with *Man (22.5 cm)* for a typical adult male hand.

## Finger only part of a score

1. In the score, select the bars you want: click the first bar, then **Shift+click** the last one. To include both hands, extend the selection over both staves.
2. Open the plugin. **Selection only** is now enabled: tick it.
3. Check that the right- and left-hand staves are inside the selection, then press **Apply**.

Only the selected bars and staves are written. The plugin also reads a few bars around the selection so the fingering joins smoothly with the rest. If a hand's staff is outside the selection, the message says *staff N is outside the selection* and that hand is skipped.

## Build the fingering around your own choices

This is the most effective way to use the plugin.

1. Run the plugin once on the passage.
2. Where you disagree, change the number yourself (only the important ones: the start of a run, the finger after a leap, the top of an arpeggio…).
3. Delete the plugin's other numbers in that passage, or simply leave them: with **Keep existing fingerings** on, everything already in the score is kept.
4. Better: undo the first run (`Ctrl+Z`), write only your key fingerings, and run the plugin again with **Keep existing fingerings** **on**.

Your numbers are anchors: the surrounding notes follow them (if you write `3` on the first note of a C major scale, the rest of the scale is fingered from there). If one of your fingerings is physically impossible in its context, the final message says how many places need a look.

## Replace an old fingering

1. Untick **Keep existing fingerings**.
2. Press **Apply**.

Plain numbers `1`–`5` are replaced. Other fingering texts (substitutions like `1-2` or `4-5`, or anything that is not a single number) are left untouched and counted in the final message: delete them by hand if you want them recalculated.

## Finger only one hand

**Right hand only:** set **Left hand: staff** to `0` and press **Apply**.

**Left hand only:** the right-hand field cannot be set to `0`, so use a selection:

1. Select the bars you want **on the lower staff only** (to select the whole staff, click its first bar and **Shift+click** its last bar).
2. Open the plugin and tick **Selection only**.
3. Keep **Right hand: staff** = `1` and **Left hand: staff** = `2`, then press **Apply**.

The right-hand staff is outside the selection, so it is skipped (the message says *staff 1 is outside the selection*), and only the left hand is fingered.

> Do not put the left-hand staff number in the **Right hand** field: that staff would be fingered as if played by the right hand.

## Finger the piano part of an ensemble or vocal score

In a score with voice, choir or other instruments, the piano staves are not 1 and 2.

1. Count the staves from the top of the score (the dialog shows *Staves in score: N*). In a song with one vocal staff, the piano is usually on staves `2` (right hand) and `3` (left hand).
2. Set **Right hand: staff** and **Left hand: staff** accordingly.
3. Press **Apply**.

Percussion staves are always skipped. Do not point a hand at a non-piano staff: the plugin would finger it as piano music.

## Finger for a child or a student

- Choose *Child, 5-8 years* or *Child, 9-12 years*, or **Custom...** with the child's measured span and **Child's hand (less mobility)** ticked.
- The plugin then prefers narrower chord shapes and moves the hand where an adult would stretch. Scale and arpeggio fingerings stay the standard ones.
- Keep **Repeated notes: write the finger only when it changes** on for a cleaner page, or off if the student needs every number.

## Number every repeated note

Untick **Repeated notes: write the finger only when it changes**. Every note then gets its number, also when the same key is played again with the same finger.

## Undo the plugin

Press **`Ctrl+Z`** (**`Cmd+Z`** on macOS) **once** right after running it: the whole operation is a single undo step. If you pressed **Stop**, there is nothing to undo — nothing was written.

## Remove all fingerings written by the plugin later on

The plugin writes standard MuseScore fingering elements. To remove them after other edits:

1. Right-click one fingering number → **Select → All similar elements** (or *Similar elements in selection* after selecting a range).
2. Press **Delete**.

Note that this also removes fingerings you wrote yourself.

## Change the language of the dialog

The dialog follows MuseScore's interface language. Change it in **Preferences → General → Language** and **restart MuseScore**. Supported: English, German, French, Italian, Spanish, Portuguese, Dutch, Polish, Czech, Swedish, Danish, Norwegian, Finnish, Hungarian, Romanian, Greek, Russian, Ukrainian, Chinese (Simplified and Traditional) and Japanese. Other languages show the English dialog.
