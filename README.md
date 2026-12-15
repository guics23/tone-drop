# Tone Drop

An ear-training game for learning where sounds sit on the tonal map: recognizing
each note by the sensation it produces relative to the tonal center.

A drone plays note **1** of a random key. Notes fall from the top of the screen and
sound as they appear. Tap the column on the bottom row where each one belongs:

```
1 · 2 · 3 4 · 5 · 6 · 7 1 · 2 · 3 4 · 5 · 6 · 7 1
```

Dots (`·`) are the notes outside the major scale (♭2, ♭3, ♯4, ♭6, ♭7). The row covers
two octaves so clusters can cross an octave; any octave counts as correct.

## How to play

- Tap a column to send the falling note there. For a cluster, tap where its
  **leftmost** note goes.
- Tap the same column again to drop it immediately (time bonus).
- Tap a falling note to hear it again.
- Keyboard: `←` `→` move, `↓` drop, `R` replay, `Space` or `P` pause.
- While paused, tap the bottom row to hear any note against the drone.

A correct landing turns green and plays again. A miss plays your placement (red)
and then the correct one (green), labeled, so you can compare the two sounds.
Misses don't pile up; they just disappear.

On phones, play in landscape. Starting a level goes fullscreen to hide the browser bar
(Android; on iPhone, add the page to the home screen instead). On short screens the top bar
slims down and the volume sliders, *New key* and *Menu* move into the ⚙ panel, which pauses
the game while it is open.

## Melody levels

| Level | Content | Correct answers to advance |
|---|---|---|
| 1. Major scale | Single notes from the major scale | 20 |
| 2. Major scale clusters | 2–3 note clusters, major scale only | 10 |
| 3. All twelve notes | Single notes, chromatic ones included | 25 |
| 4. Chromatic clusters | 2–3 note clusters with at least one chromatic note | 20 |
| 5. Free play | Singles and clusters up to 4 notes | — |

Any level can be chosen from the menu. Advancing a level changes the key.

## Chord mode

A separate track, chosen from the menu (melody levels don't lead into it). A chord falls
with all its notes sounding together; place it so its notes land on the right degrees,
leftmost note on the column you tap. After it lands you see its name in the key, e.g.
`ii7`, `V7`, `VI7 (V7/ii)`, `♭VII7 (backdoor)`. On a miss you also see the chord you placed
(e.g. `III7`), and hear both.

Each key is established with a I–IV–V7–I cadence; press **Cadence** (or `K`) to hear it
again. Instead of the drone, a slow swing groove keeps 1 in the ear: a bass on 1 (two-feel,
beats 1 and 3), a swung ride and a hi-hat on 2 and 4, all unpitched except the bass. Tapping a falling chord plays it as an
arpeggio, then together. Symmetric chords (°7) count as correct anywhere they fit.

| Level | Chords | Correct answers to advance |
|---|---|---|
| 1. Diatonic triads | I ii iii IV V vi vii° | 20 |
| 2. Diatonic sevenths | I∆7 ii7 iii7 IV∆7 V7 vi7 viiø7 | 20 |
| 3. Secondary dominants | V7/ii, V7/iii, V7/IV, V7/V, V7/vi + diatonic sevenths | 20 |
| 4. Borrowed & substitutes | iv7, ♭VII7, ♭VI∆7, ♭III∆7, ♭II∆7, ♭II7, ♭VI7, ♯ivø7, ♯i°7 + diatonic sevenths | 25 |
| 5. Shells | 3rd + 7th (3–7 or 7–3), no root: diatonic sevenths and secondary dominants | 20 |
| 6. Rootless voicings | A/B forms, no root: ii9, V13, I∆9, I6/9… | 20 |
| 7. Altered & substitute dominants | 7♭9♭13 into minor chords (V7/ii, V7/iii, V7/vi), subV7, backdoor | 20 |
| 8. Free play: voicings | Every chord, as a shell or a rootless voicing | — |

From level 5 on, chords come as jazz piano voicings, the way you'd hear them on a record.
The voicing is what you hear and place: no root is played under it, and the groove's bass
stays on 1.
Labels show only the chord symbol, e.g. `ii7`, `♭VII7`, with no function (`V7/ii`, backdoor…),
and only on levels 1–4, where chords fall in root position. Voicings get no symbol: without
the root their notes fit more than one chord, so only the scale degrees are shown.

## Details

- **Drone:** pure sine tones on octaves of 1 only, under the same slow swing groove as
  the chord track (bass on 1, unpitched ride and hi-hat), so no other scale degree is
  implied. The groove stops while the game is paused and restarts on beat 1.
- **Volume:** the *Drone* and *Groove* sliders are separate, so the melody track can be
  played over the groove alone (drone at zero), which is harder. The chord track has no
  drone, so only *Groove* is shown there.
- **Resolutions:** a non-diatonic chord is followed by a chord it resolves to, as in a real
  tune: `V7/ii → ii7` or `II7`, `♭VII7 → I∆7` or `vi7`, `♯ivø7 → VII7`… The `RESOLUTIONS`
  table in `index.html` lists them by roman numeral and is meant to be edited. A target is
  picked at random among those in the level's pool. The automatic key change waits for a
  pending resolution.
- **Key changes:** a new random key every 10 pieces (`KEY_EVERY`), at each level-up,
  or with the *New key* button.
- **Speed:** pieces fall faster as your streak grows; a miss resets it.
- **Weak spots:** an error rate per scale degree (and per chord, in chord mode) is stored
  in `localStorage`, and the ones you miss more often are picked more often.

## Running

It's a single self-contained `index.html` with no dependencies. Open it in a browser,
or serve the folder:

```sh
python3 -m http.server 8765
```

then visit <http://localhost:8765/>.
