# Pulsework

[Open the rhythm trainer](https://bunsenstraat.github.io/pulsework/) in desktop Chrome or Edge. You can also download index.html and open it directly. The app has no server or build dependencies.

## First practice

1. Connect your piano over USB. Open **Connect MIDI**, grant permission and play a note to check the input. Without MIDI, tap **F** for left and **J** for right.
2. Choose a pattern in **Library**. Try **Charleston** for a single hand or **Bossa Nova** for both.
3. **Listen** plays the written accents. Set the BPM and lead-in, then press **Practice** to play along with the pattern while your timing is scored. When you know it, press **Start** or Space to play with just the click. A beat is one denominator unit. The lead-in sounds even if the practice click is off.
4. In two-hand mode play below the split for the left hand and at or above it for the right. The default split is middle C, MIDI note 60. Single-hand patterns accept any pitch. Only attacks are evaluated.
5. Turn off Loop to finish at the end of the current pass. Open **Progress** to compare takes and inspect each hand.

For a break between passes, select a lead-in length, enable **Loop** and check **Repeat lead-in** before starting. Start, Practice and Listen will repeat the same count-in between passes. Each reset shows the bar and beat, then restarts the custom click at its first step. There are no targets during the reset. Early and late hits can still match a target within 150 ms of the boundary. Leave the checkbox off for continuous looping.

Choose **RH sound** and **LH sound** below the transport to give each hand its own voice in Practice and Listen: Classic, Piano, Marimba, Drum or Hi-hat. All of them are synthesized and start at the same instant, so the choice never affects timing or scoring.

Check **F/J sound** to hear your taps when playing on the computer keyboard. F uses the left-hand sound and J the right-hand sound. Unlike the pattern and metronome, a tap cannot be scheduled ahead, so you hear it slightly after you press the key. The app shows an estimate when you turn it on. Scoring uses the key press itself. Listen to the click for timing, not to the tap sound, and avoid Bluetooth audio. Notes from a MIDI piano never trigger this sound.

Uncheck **Moving line** to hide the line that follows the notes, so you rely on your ears instead. It can be switched while playing. The metronome steps and note results stay visible.

## Building speed

Set your starting BPM, then open **Auto tempo** above the score. Choose the increase, how many complete loops to play at each speed and a maximum BPM. For example, start at 80 and increase by 5 every 3 loops up to 100. Loops 1–3 play at 80, loops 4–6 at 85 and so on. The last increase stops at the limit. Playback continues until you stop.

Start, Practice and Listen use this setting. With Repeat lead-in enabled, the reset clicks introduce the upcoming tempo. Stopping restores the initial speed. Progress shows the starting and final playing speeds for the take. Tap the tempo summary to change or disable it before the next take.

Early notes are blue, on-time notes green, late notes orange and missed notes pink. On the timing display, the upper row shows right-hand hits and the lower row shows left-hand hits.

## Emphasizing notes

Open **Edit pattern** and tap a note on the staff to toggle its **>** accent. Alternatively choose **Accent** and tap grid cells, or Shift-click a cell. On a rest this creates an accented note. Tap an accent again with the Accent tool to make it a normal note. The Note tool adds or removes notes.

Listen and the Replay target emphasize the marked notes independently of the metronome. Try the **Offbeat accents** preset. Practice with MIDI to compare average velocity for normal and accented attacks in each hand. A positive difference means the marked notes were struck harder on average. Select a note after the take to see its average velocity. Velocity does not change timing scores.

When recording into the editor, optionally set a velocity threshold from 1 to 127. Notes at or above the threshold become accents. Zero disables automatic marking. The computer keyboard has fixed velocity and does not provide dynamics feedback.

## Review weak notes

After Start or Practice stops, the score shows the percentage of attempts that landed inside the target window for each written onset. The right and left hands are scored separately. Black notes were not evaluated. Green means at least 80% on time. Below 80%, the most common error determines the color. Blue means early, orange means late, pink means missed, and purple means multiple error types tied.

Select a note to see the attempt count, early and late hits, misses, average offset from the target and timing spread. Spread is the standard deviation of matched offsets. Extra hits affect overall accuracy without being assigned to a written note. The targets include swing, tempo changes and intentional placement. Only completed judgments count when you stop partway through a pass.

The first suggestion favors repeated trouble over isolated errors by ranking each note by its number of errors divided by attempts plus one. The arrows step through that ranking. **Loop this spot** prepares the selected beat with a beat on either side when available, within your current practice region. Press **Start** when ready.

Progress marks takes played with **Practice** as “With pattern”, since hearing the rhythm makes it easier to match.

**Progress → Score** reopens snapshots of the last 30 scored takes in this browser, even without Record take enabled. Older entries from before this feature have summary statistics only.

## Loop a passage

1. While stopped, open **Region** beside **Loop**. Tap a bar label for a whole bar, or tap the first and last beats of a passage. The second beat you choose is included. For a single beat, tap once and apply. The numbered fields work across longer scores.
2. Select **Apply region**. The shaded passage becomes the target for Start, Practice and Listen. A label such as **1.4–2.2** means bar 1 beat 4 through bar 2 beat 2. Use the same button to change the selection. Turn Loop off to finish after one pass, or choose **Full pattern** to clear the selection.
3. Give any region a name before applying it to keep several shortcuts. Save or update your library pattern to retain the named regions and active selection. Library export includes them.

Each pass counts once toward Auto tempo and alternating feel exercises. Reset bars use the selected lead-in length. The custom click begins at the corresponding beat in the score and repeats from that position for each pass. Practice recordings and timing results cover only the selected passage. The pattern editor and its Record button still operate on the complete pattern.

## Hands and live feedback

On a two-hand pattern, choose **Split** under Timing feedback to see independent right and left timing trails, latest results, accuracy, average offsets and on-time counts. Switch back to **Combined** during playback without losing your take. The browser remembers this display preference.

To learn one part at a time, use **Both hands** below the pattern title to choose **Right only** or **Left only** before starting. Use the same MIDI split as when practicing both hands, or **J** for right and **F** for left. The other staff stays visible but dimmed. Listen, practice scoring and recorded practice takes use only your selected hand. Return to **Both hands** when ready. This choice leaves your stored pattern and editor unchanged and resets when you load another pattern.

## Writing and recording

Choose **New** for meter and length. **Edit pattern** shows the current bar. Change the divisions of individual beats for each hand or set the whole bar. When changing grid resolution, only notes that align with the new grid survive. Add or duplicate bars as needed.

Use **Record** to replace or overdub one pass. Each note snaps to the nearest grid point. Recording always gives at least one lead-in bar. Review the result, undo if necessary and **Save** before loading another pattern.

## Feel and placement

Open **Feel** above the staff. Choose **Compare** to hear a two-note exercise for four beats before and four beats after the change. With placement enabled the comparison keeps the subdivision fixed so you can focus on the delay. **Apply feel** changes the current exercise. **Save** keeps these settings with the pattern. Choose **Manual** and apply to restore your original swing values.

### Learn to play behind the beat

New to this? Work through the presets in order at 60–100 BPM. Move on when most notes are on time for a few loops.

| Step | Delay | Tolerance | On time after the beat |
| --- | --- | --- | --- |
| Adaptive swing | none | your normal setting | on the beat |
| 1 · Lean way back | 60 ms | ±40 ms | 20–100 ms |
| 2 · Settle in | 50 ms | ±30 ms | 20–80 ms |
| 3 · Tighten up | 45 ms | ±20 ms | 25–65 ms |
| Jazz solo | follows the tempo | ±12 ms | follows the tempo |

Start with Adaptive swing until the offbeats feel settled. Steps 1 to 3 then exaggerate the delay and narrow it down. Playing exactly on the click counts as early in every step, so an on-time note means you really played behind. Keep meeting the band on the offbeats.

### Three listening exercises

Search the Library for “Feel”. Use wired audio. Check input compensation with a familiar on-beat exercise before training small offsets. Keep compensation fixed while practicing placement.

1. **Swing at speed**. Start at 180 BPM, or slower if needed. Listen to the second eighth, then try it with just the beat clicks. Raise the tempo every four loops. The grid barely changes below 180. From about 210 upward, notice how the short note gets more room relative to the beat.
2. **Meet on the offbeat**. Start at 150 BPM, or slower if needed. Listen to two passes. On the first, play both hands together. On the second, hold the left hand steady, delay the right hand on each numbered beat, and reunite on every swung “and”. If you tend to rush, try exaggerating the separation at a slower tempo, then reduce it. Check the subdivisions separately. If they move earlier over the take, try keeping only the offbeat clicks audible.
3. **Relaxed bossa**. Try 90 BPM. Keep the left hand steady. Alternate between playing the right-hand figure on the straight grid and placing the whole figure 25 ms behind. Keep the spaces between notes unchanged. Try 15 ms next. This is a coordination exercise, not a prescription for Brazilian or Latin styles.

Use **Record take** to review each attempt. In Replay, listen once to the played hands alone, then add the click and target. A steady delay sounds different from gradually slowing down.

### How the targets work

The adaptive swing percentage is the offbeat location within a beat. It models the accompaniment, meaning the drummer’s ride cymbal. Pulsework interpolates between these settings and holds 71% below 120 BPM and 55% above 300.

| BPM | 120 | 150 | 180 | 210 | 240 | 270 | 300 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Grid | 71% | 70% | 69% | 67% | 65% | 58% | 55% |

Soloists usually play straighter than the ride cymbal. **Jazz solo** gets there by delaying the beat notes while the offbeats stay on this grid. At 150 BPM a 30 ms delay leaves the solo line swinging at about 62%, against 70% on the cymbal.

Auto tempo recalculates both the grid and auto delay. Even subdivisions follow the swing grid. Odd divisions retain their spacing. A beat means one denominator unit. The model is designed around quarter-note beats in 4/4. **Match click swing** controls the click subdivision independently of note placement. Uncheck it to keep your custom metronome swing. The metronome never follows the hand delay.

**Auto delay** uses 7.5% of the current beat up to 150 BPM, capped at 45 ms, then tapers evenly to 4% at 300 BPM and above. Measured soloists also delay less as tempo rises, and the taper keeps the solo line from swinging backwards at fast tempos. The exact slope is a practice choice. Manual delay is adjustable from 5 to 85 ms. Beat-only delay is limited to half the distance to the next grid slot on dense beats. **Alternate loops** turns Loop on and starts with an unshifted pass. Editor recording uses the delayed setting for its single pass.

In placement practice, grading uses a separate tolerance (default ±12 ms) around the intended onset for each note. A +30 ms target played 20 ms after the grid is 10 ms early relative to the goal. The report compares actual and intended averages for the selected hand or hands. Timing spread is the standard deviation of matched timing errors. With at least eight hits in a group, the app compares the first four and last four of the latest twelve errors and flags a change of at least the tolerance or 8 ms, whichever is larger. Check for drift separately from the average.

### Research behind the exercises

[Friberg and Sundström (2002)](https://afrigal.online/wp-content/uploads/2021/05/Friberg-Sundstrom-2002-swing-musperc-final.pdf) observed that drummers’ eighth-note ratios fall as tempo rises, passing through the 2:1 triplet feel (67%) only at about 200 BPM. The adaptive curve is a smoothed fit to the [ride cymbal swing ratios measured in 67 recordings](https://www.audiolabs-erlangen.com/resources/MIR/2017-JNMR-SwingRatio) from the Weimar Jazz Database. Only two of those are slower than 110 BPM and five are faster than 265, so treat both ends as estimates. Individual drummers differ: Art Blakey measures around 77% at medium tempos. [Nelias and colleagues (2022)](https://www.nature.com/articles/s42005-022-00995-z) studied soloists delaying beat notes while coordinating the offbeats with the rhythm section. The authors distinguish this subtle effect from a more pronounced laid-back feel. [Research on performed samba](https://www.tandfonline.com/doi/full/10.1080/09298215.2020.1767655) illustrates how placement can vary by subdivision and style. Pulsework’s curves, tolerances and exercises are practice choices. Real performances vary by musician, ensemble and repertoire.

## Replay your performance

Check **Record take** above the score before pressing Start. Play the exercise, press Stop, then open **Replay**. Editor recordings also create a replay automatically. Each take preserves the input timing after latency compensation, MIDI pitch, key velocity and duration. F and J use two fixed pitches. Playback synthesizes the notes locally without using a microphone. It does not capture your piano’s sound or sustain pedal.

The upper lane shows the right hand and the lower lane shows the left. Compare the colored notes with the gray score markers. Mute either hand, add the target rhythm or the recorded clicks, and slow the take to 75% or 50%. Click the timeline to jump. The editor’s guide uses the grid after recording. The opening count-in is skipped, while reset bars and tempo changes remain part of the take.

Replay stores the latest 30 performances in this browser using IndexedDB. Choose a recording from the dropdown or open a practice recording from Progress. Deleting a recording keeps the timing statistics. Library exports contain patterns only.

## Click practice

The metronome is also a small drum machine. Pick **Click**, **Kick**, **Snare**, **Hi-hat**, **Ride** or **Rim**, then tap the steps where it should play. Every instrument has its own row, so several can sound on the same step. Dots on a step show the other instruments there. The drums are synthesized and use the same schedule as the click, so they follow its swing exactly. The volume and on/off switch control all of them.

For a quick start, choose a groove: **Jazz ride**, **Shuffle** or **Bossa nova** in four, or **Jazz waltz** in three. A groove silences the click and sets the click swing. You can edit it like any other beat. **My beat** brings back the last beat you made yourself. The jazz grooves use the suggested swing for the current tempo. Choose **Adaptive swing** under Feel to keep following the tempo. While Feel controls the click swing, it overrides the swing of the groove, so set Feel to **Manual** for a straight bossa.

Use **Cycle** to step through Off, Ghost, Soft, Click, Accent and Strong. On a drum, the first tap gives a normal hit. Or choose a level and tap several cells to apply it directly. The five audible levels differ in both pitch and volume. Try **Offbeats** with eighths or silence individual beats while the score continues. The sliders button opens the custom cycle editor. Save named click patterns here, drums included. A cycle can span 1–128 beats with 1–64 slots per beat. An odd-length cycle against 4/4 shifts the click across the bar line.

The score and click have independent swing controls. At 50% the midpoint is straight. At 67% it falls around two thirds of the way through the beat. Even subdivisions stretch proportionally on each side of the midpoint. Odd divisions stay even. For swung jazz practice set click swing to match the score if subdividing.

## Timing and storage

MIDI event timestamps are compared with the Web Audio output timeline. The nearest unclaimed onset for that hand within 150 ms is matched. The default on-time tolerance is ±40 ms. Change it under **Feel** above the staff. Without a delay the value applies to every pattern. A feel with a delay keeps its own tolerance. Accuracy counts on-time hits divided by matched notes, missed notes and extras combined. Signed offset averages matched notes only. Use mean absolute error in Details to spot early and late errors that cancel out. Very dense rhythms can create ambiguous matches.

Use wired audio and keep the tab visible. Switching tabs stops playback. Adjust compensation in settings if the hardware introduces a known delay. Positive values subtract delay from input timestamps.

The current draft, saved patterns, named clicks and last 500 scored takes use local browser storage. Clearing site data removes them. Library export and import move saved score patterns only. The downloaded file and hosted version use separate storage.

## Assets

DM Sans and Bravura fonts and Lucide icons are embedded with their respective license notices in the licenses template in index.html.
