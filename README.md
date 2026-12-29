# Pulsework

[Open the rhythm trainer](https://bunsenstraat.github.io/pulsework/) in desktop Chrome or Edge. You can also download index.html and open it directly. The app has no server or build dependencies.

## First practice

1. Connect your piano over USB. Open **Connect MIDI**, grant permission and play a note to check the input. Without MIDI, tap **F** for left and **J** for right.
2. Choose a pattern in **Library**. Try **Charleston** for a single hand or **Bossa Nova** for both.
3. **Listen** plays the written accents. Set the BPM and lead-in, then press **Start** or Space to practice. A beat is one denominator unit. The lead-in sounds even if the practice click is off.
4. In two-hand mode play below the split for the left hand and at or above it for the right. The default split is middle C, MIDI note 60. Single-hand patterns accept any pitch. Only attacks are evaluated.
5. Turn off Loop to finish at the end of the current pass. Open **Progress** to compare takes and inspect each hand.

For a break between passes, select a lead-in length, enable **Loop** and check **Repeat lead-in** before starting. Practice and Listen will repeat the same count-in between passes. Each reset shows the bar and beat, then restarts the custom click at its first step. There are no targets during the reset. Early and late hits can still match a target within 150 ms of the boundary. Leave the checkbox off for continuous looping.

## Building speed

Set your starting BPM, then open **Auto tempo** above the score. Choose the increase, how many complete loops to play at each speed and a maximum BPM. For example, start at 80 and increase by 5 every 3 loops up to 100. Loops 1–3 play at 80, loops 4–6 at 85 and so on. The last increase stops at the limit. Playback continues until you stop.

Practice and Listen use this setting. With Repeat lead-in enabled, the reset clicks introduce the upcoming tempo. Stopping restores the initial speed. Progress shows the starting and final playing speeds for the take. Tap the tempo summary to change or disable it before the next take.

Early notes are blue, on-time notes green, late notes orange and missed notes pink. On the timing display, the upper row shows right-hand hits and the lower row shows left-hand hits.

## Writing and recording

Choose **New** for meter and length. **Edit pattern** shows the current bar. Change the divisions of individual beats for each hand or set the whole bar. When changing grid resolution, only notes that align with the new grid survive. Add or duplicate bars as needed.

Use **Record** to replace or overdub one pass. Each note snaps to the nearest grid point. Recording always gives at least one lead-in bar. Review the result, undo if necessary and **Save** before loading another pattern.

## Replay your performance

Check **Record take** above the score before pressing Start. Play the exercise, press Stop, then open **Replay**. Editor recordings also create a replay automatically. Each take preserves the input timing after latency compensation, MIDI pitch, key velocity and duration. F and J use two fixed pitches. Playback synthesizes the notes locally without using a microphone. It does not capture your piano’s sound or sustain pedal.

The upper lane shows the right hand and the lower lane shows the left. Compare the colored notes with the gray score markers. Mute either hand, add the target rhythm or the recorded clicks, and slow the take to 75% or 50%. Click the timeline to jump. The editor’s guide uses the grid after recording. The opening count-in is skipped, while reset bars and tempo changes remain part of the take.

Replay stores the latest 30 performances in this browser using IndexedDB. Choose a recording from the dropdown or open a practice recording from Progress. Deleting a recording keeps the timing statistics. Library exports contain patterns only.

## Click practice

Use **Cycle** to step through Off, Ghost, Soft, Click, Accent and Strong. Or choose a level and tap several cells to apply it directly. The five audible levels differ in both pitch and volume. Try **Offbeats** with eighths or silence individual beats while the score continues. The sliders button opens the custom cycle editor. Save named click patterns here. A cycle can span 1–128 beats with 1–64 slots per beat. An odd-length cycle against 4/4 shifts the click across the bar line.

The score and click have independent swing controls. At 50% the midpoint is straight. At 67% it falls around two thirds of the way through the beat. Even subdivisions stretch proportionally on each side of the midpoint. Odd divisions stay even. For swung jazz practice set click swing to match the score if subdividing.

## Timing and storage

MIDI event timestamps are compared with the Web Audio output timeline. The nearest unclaimed onset for that hand within 150 ms is matched. The default on-time tolerance is ±40 ms. Accuracy counts on-time hits divided by matched notes, missed notes and extras combined. Signed offset averages matched notes only. Use mean absolute error in Details to spot early and late errors that cancel out. Very dense rhythms can create ambiguous matches.

Use wired audio and keep the tab visible. Switching tabs stops playback. Adjust compensation in settings if the hardware introduces a known delay. Positive values subtract delay from input timestamps.

The current draft, saved patterns, named clicks and last 500 scored takes use local browser storage. Clearing site data removes them. Library export and import move saved score patterns only. The downloaded file and hosted version use separate storage.

## Assets

DM Sans and Bravura fonts and Lucide icons are embedded with their respective license notices in the licenses template in index.html.
