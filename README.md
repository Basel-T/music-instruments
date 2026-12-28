# Music Instruments

Virtual instruments that run in the browser on iPhone and iPad (and on computers).

## Bagpipe (`bagpipe/`)

A Great Highland Bagpipe chanter with drones.

- **8 holes**: the back hole (left thumb) plus 7 front holes.
- The phone is held from behind, so the sides are mirrored: the 4 right-hand holes are on the **left** of the screen, and the 3 left-hand holes and back hole are on the **right**.
- **Fingering: REAL** needs one finger per hole (7 touches, for iPad). **Fingering: EASY** (default on phones, which track about 5 touches) lets one finger also cover the holes above it on its side.
- Hold a finger on a hole to cover it, and lift it to open the hole. You can use as many fingers as you like at once.
- **Back hole: ON** adds the back hole above the three left-hand holes. It works the other way round: closed until you press it, open (High A) while you hold it. When OFF it always stays closed.
- **Lower holes: ON/OFF** sets whether the holes below the note change its sound.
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

Keyboard: `E R T` (left hand), `U I O P` (right hand), hold `Q` to open the back hole when it is on, `Space` starts and stops.

On iPhone, if you hear nothing, check that the ring/silent switch is not on silent.

The holes below the note change its pitch and tone too: covering them makes it flatter and darker, opening them sharper and brighter. `CENTS`, `NEAREST` and `DARK` in `bagpipe/index.html` set how much; they are estimates, not measurements.

## Multi-tenor (`tenors/`)

Five marching tenor drums (quints), seen from the player's side: 6" spock in the middle, 10" (1) and 12" (2) inside, 13" (3) and 14" (4) outside.

- Tap a head for a stroke, or the metal rim for a rim click. **Rims: OFF** makes the whole drum a head.
- **Hold to roll: ON** turns a held finger into a roll.
- Slide across the drums for a sweep. Turning the device upright rearranges the drums to fit.

- **My drums** replaces any drum with your own recording, from the microphone or from an audio or video file. The hit is cut out automatically and kept in that browser (IndexedDB). Rolls use it too.

Keyboard: `1`-`4` are the drums, `5` the spock, `Shift` plays the rim.

## Sound credits

The chanter notes and drones are recordings of a real Great Highland bagpipe by IowaSpaceWizard, from the Freesound pack [Great Highland bagpipe samples](https://freesound.org/people/IowaSpaceWizard/packs/29644/) ([CC0](https://creativecommons.org/publicdomain/zero/1.0/)). They were tuned to the pipe scale (Low A = 488 Hz) and looped for this app in `bagpipe/audio/`.

Each tenor drum combines two recordings: the mallet strike and rim click from the "Marching Tenor" kit in MuseScore's MS Basic / MuseScore_General SoundFont (MIT licence, see `tenors/audio/LICENSE.txt`), and the ring of a single-headed drum from [Rototoms](https://freesound.org/people/vladimirugel/packs/26230/) by vladimirugel (CC0), tuned to F♯5, A4, F♯4, D4 and B♭3.
