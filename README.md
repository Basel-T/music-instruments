# Music Instruments

Virtual instruments that run in the browser on iPhone and iPad (and on computers).

## Bagpipe (`bagpipe/`)

A Great Highland Bagpipe chanter with drones.

- **8 holes**: the back hole (left thumb) plus 7 front holes.
- The phone is held from behind, so the sides are mirrored: the 4 right-hand holes are on the **left** of the screen, and the 3 left-hand holes and back-hole button are on the **right**.
- **Fingering: REAL** needs one finger per hole (7 touches, for iPad). **Fingering: EASY** (default on phones, which track about 5 touches) lets one finger also cover the holes above it on its side.
- Hold a finger on a hole to cover it, and lift it to open the hole. You can use as many fingers as you like at once.
- The back hole is **closed** unless you tap its button to open it (that gives High A).
- The note comes from the highest open hole, like on a real chanter:

| Highest open hole | Note |
|---|---|
| none (all covered) | Low G |
| right little finger | Low A |
| right ring | B |
| right middle | C♯ |
| right index | D |
| left ring | E |
| left middle | F♯ |
| left index | High G |
| back (thumb) | High A |

Two tenor drones and one bass drone play under the chanter. You can turn them on or off.

Keyboard: `E R T` (left hand), `U I O P` (right hand), `Q` toggles the thumb hole, `Space` starts and stops.

On iPhone, if you hear nothing, check that the ring/silent switch is not on silent.

## Sound credits

The chanter and drones are recorded samples, retuned and looped for this app (`bagpipe/audio/`), taken from [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts):

- Chanter notes: Fluid Soundfont (FluidR3_GM), [CC BY 3.0 US](https://creativecommons.org/licenses/by/3.0/us/)
- Drones (`drones.wav`): Musyng Kite Soundfont, [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/); the adapted file is shared under the same licence
