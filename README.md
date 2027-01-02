# Practice

[![License](https://img.shields.io/github/license/ggmolly/phigrospp-practice)](LICENSE)

A mod for [Phigros++](https://github.com/ggmolly/PhigrosPlusPlus) that adds a Practice switch next to the Mirror one of the song list and of chapter 8's song screen. With it on, a song opens paused on a timeline: drag the two ends of the section to practice, pick a speed from 0.25× to 2× and whether the section loops, then resume. The section plays from its start, right where it was trimmed, with the score and the counts back at zero. The golden mark under the timeline is where resuming plays from: drag it anywhere in the section, and a section paused midway goes on from there. Tapping a time types it, in seconds. The song never ends, so nothing of it is saved: no record, no replay, nothing sent to phigros.tools. A button in the replay player starts the same practice on the mistakes of the replay being watched.

![The ends of a section dragged on the timeline, the speed set, then the section played](preview.gif)

## Install

Open the **Mods** tab of the game's settings and pick Practice in the catalog, or open [this link](phigrospp://install/ggmolly/phigrospp-practice) on the device.

## Settings

![The Practice switch lit next to Mirror on the song list](switch.jpg)

| Setting | |
|---|---|
| Practice mode | The same switch as the one on the song list |
| Challenge timing | Off by default. On, hits are judged as strictly as in challenge mode, a perfect within about 40 ms instead of 80 |
| Practice speed | From 0.25× to 2×, the music's pitch follows it |
| Loop the section | Off, the song pauses at the section's end |
| Lead-in | Seconds of music played before the section starts, none by default |

The speed, the challenge timing (the swords) and the loop are also on the timeline, which shows whenever the song is paused. Dragging an end of the section shows the chart there.

![The timeline with a section from 0:34.7 to 0:59.1, the speed at 0.95× and the loop switch](timeline.jpg)

## From a replay

![The replay player with its seek bar marked where the replay went wrong, and a target button at the end of its row](replay.jpg)

While a replay is watched, its player has one more button, a target. It starts the song again as a practice of the mistakes nearest to where the replay was: the goods, bads and misses less than two seconds apart make the section, with two seconds around them, and a replay without any mistake gives the four seconds around that moment. The practice lasts until the song list, whatever the Practice switch says.

![The timeline with the replay's goods in blue and its bads and misses in red, the section set on a group of them from 0:50.8 to 1:16.2](mistakes.jpg)

The timeline shows the replay's goods in blue and its bads and misses in red, so the section's ends can be moved with them in sight.

## From the result screen

The result screen of a play that wasn't perfect has a Practice button right of its retry one. It starts the song again as a practice of the 10 seconds that cost the most accuracy, with the play's mistakes on the timeline.

## How it works

The game makes every note when a level starts and destroys each one once it's judged. To start a section, the mod asks Phigros++ to put the song at its start (`phigrospp.jump`), which destroys the notes left, has the game make the ones up to the section's end again and moves the music, then it sets the score back to zero. The game's time comes from a clock that ignores the music's pitch, so at other speeds the mod gives it where the music really is.

The level is told it can't end and that it doesn't count (`phigrospp.counts`), so it isn't recorded and the game never reaches the result screen, where it saves a play. Challenge mode, replays and the songs of a room, its 1v1s and tournament matches included, play as usual.

It needs Phigros++ 1.14.0 or newer. On iOS it needs JIT, its hooks aren't written into the IPA.
