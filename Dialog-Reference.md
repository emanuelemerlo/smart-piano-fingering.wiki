# Dialog Reference

![The dialog](https://raw.githubusercontent.com/emanuelemerlo/smart-piano-fingering/main/docs/smart-piano-fingering-window.png)

The dialog uses the language of MuseScore's interface. The text below uses the English labels.

## Version badge

Top-right corner: *Version 2.3.0*. Please mention it whenever you report a problem.

## Right hand: staff

The number of the staff played by the right hand. Staves are counted from the top of the score, starting at `1`. The line *Staves in score: N* tells you how many staves the score has.

## Left hand: staff (0 = none)

The staff played by the left hand. `0` means no left hand (only the right hand is fingered). If you choose the same staff for both hands, it is fingered once, as right hand.

> All notes of all voices on a staff are treated as played by that hand. Notes written on one staff but displayed on the other (**cross-staff notes**) get the hand of the staff where they are displayed.

## Hand

The hand of the player. Each profile is defined by the **span between thumb and little finger**, with the hand spread as far as possible on a table.

| Profile | Span | Reaches (at most / comfortably) |
|---|---|---|
| Child, 5-8 years | 14.5 cm | a sixth / a fifth |
| Child, 9-12 years | 17 cm | a seventh / a sixth |
| Small hand | 19 cm | a seventh (an octave at the edge) / a sixth |
| Woman (default) | 20 cm | an octave / a seventh |
| Man | 22.5 cm | a ninth / an octave |
| Large hand | 24 cm | a tenth / a ninth |
| Custom... | your measurement | — |

Under the selector the dialog shows how far the chosen hand reaches, for example *Reaches an octave at most, a seventh comfortably.*

### Custom...

- **Span thumb - little finger (cm)**: from 12 to 28 cm, in steps of 0.5 cm.
- **Child's hand (less mobility)**: tick it for a child. A child's hand is not simply a small adult hand: the long fingers open less, stretches between 3-4-5 strain sooner, the thumb passage is shorter and harder, and the fifth finger is weaker.

The hand changes how wide a chord can be and how much each stretch costs. It **never** changes the standard scale and arpeggio fingerings, which are the same for every hand.

## Keep existing fingerings

- **On**: fingerings already in the score are never changed. Plain numbers `1`–`5` are used as **anchors**: the rest of the passage is fingered around them.
- **Off**: plain numbers `1`–`5` are replaced by the plugin's fingering. Any other fingering text (for example a substitution `1-2`, or `4-5`) is **never** touched; the final message tells you how many notes were left untouched.

## Repeated notes: write the finger only when it changes

On by default. When the same key is struck again with the same finger, the number is written only on the first stroke, and again where the finger changes. This keeps the score readable in repeated-note passages and pedals. Turn it off to have a number on every note.

## Selection only

Available only when there is a **range selection** in the score (select it before opening the plugin). Only the selected staves and bars are written. A few bars before and after the selection are read, so that the fingering fits what comes before and after.

## Apply / Stop / Close

- **Apply** starts the calculation. A progress bar shows how far it is.
- **Stop** interrupts it. **Nothing is written** when you stop.
- **Close** closes the dialog.

The fingering is written into the score only when the calculation is complete, as a single operation: **one** `Ctrl+Z` / `Cmd+Z` undoes all of it.

Do not edit the score while the calculation is running.

For the messages shown at the bottom of the dialog see [[Messages and Troubleshooting]].
