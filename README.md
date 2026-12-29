# Pebble The Penguin: Beat Rush

An original 16-bit side-scroller. Pebble runs Ice Shelf Act 1, a fusion of tight platforming and momentum: variable jumps, stomps, wall jumps, ground pounds, spin dashes, slopes, a loop, springs and boost pads. The music is part of the stage. Groove adds stems, crystals chime in key, and some platforms and enemies move on the beat.

The deployed game is one plain-JS file, `index.html`, drawn with Canvas and synthesised with Web Audio. There is no Phaser, no build step, and no external assets. Custom collision is what lets the slopes and the loop work; Phaser Arcade is axis-aligned and would fight those set pieces.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server
```

The site is published from `main` by the **Deploy GitHub Pages** workflow, at <https://raul-gharu.github.io/pebble-rush-grok/>.

## Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Run | Left and right pads | Arrows, or A / D |
| Jump | JUMP. Let go early for a shorter hop | Space, W, Up, or Z |
| Spin dash | Hold SPIN on the ground, then release. Swipe down on the left pad to crouch | Hold X or Shift. Down crouches |
| Ground pound | SPIN in the air | X or Shift in the air |
| Pause | II | Esc or P |
| Mute | Sound button on the title screen | M |

## This slice

Ice Shelf Act 1 is open. Crystal Caves and Aurora Summit are shown as coming soon. v1 remains in the git history.

## Licence

Everything in the game is original: the penguin, the stage, the drawings and the chiptune. Nothing is taken from another game. There are no third-party art or audio files to licence.
