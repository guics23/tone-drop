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
- Keyboard: `←` `→` move, `↓` drop, `Space` replay, `P` pause.
- While paused, tap the bottom row to hear any note against the drone.

A correct landing turns green and plays again. A miss plays your placement (red)
and then the correct one (green), labeled, so you can compare the two sounds.
Misses don't pile up; they just disappear.

On phones, play in landscape.

## Levels

| Level | Content | Correct answers to advance |
|---|---|---|
| 1. Major scale | Single notes from the major scale | 20 |
| 2. Major scale clusters | 2–3 note clusters, major scale only | 10 |
| 3. All twelve notes | Single notes, chromatic ones included | 25 |
| 4. Chromatic clusters | 2–3 note clusters with at least one chromatic note | 20 |
| 5. Free play | Singles and clusters up to 4 notes | — |

Any level can be chosen from the menu. Advancing a level changes the key.

## Details

- **Drone:** pure sine tones on octaves of 1 only, with a soft rhythmic pulse on 1,
  so no other scale degree is implied.
- **Key changes:** a new random key every 10 pieces (`KEY_EVERY`), at each level-up,
  or with the *New key* button.
- **Speed:** pieces fall faster as your streak grows; a miss resets it.
- **Weak spots:** an error rate per scale degree is stored in `localStorage`, and
  notes you miss more often are picked more often.

## Running

It's a single self-contained `index.html` with no dependencies. Open it in a browser,
or serve the folder:

```sh
python3 -m http.server 8765
```

then visit <http://localhost:8765/>.
