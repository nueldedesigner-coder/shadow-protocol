# SHADOW PROTOCOL — Operation: Black Veil

*The truth is behind the firewall.*

A third-person 3D stealth-action game that runs in the browser (Three.js / WebGL), with a realistic look: a daylit corporate lobby, photo textures, image-based lighting and animated human characters. OpenGame Hackathon entry, Action & Adventure category.

## Run it

- Open `index.html` in a desktop browser (Chrome, Edge or Firefox).
- Three.js r128 and the bloom post-processing scripts load from cdnjs / jsDelivr, so an internet connection is needed.
- The game loads its model and textures from the `assets/` folder, so serve the folder rather than double-clicking: `python3 -m http.server 8000`, then open http://localhost:8000.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Move |
| Mouse | Look (click to lock the pointer, or hold and drag) |
| Shift | Sprint (loud — guards hear it through walls) |
| C | Crouch toggle (quiet, harder to see, hides behind desks) |
| E | Interact · hack · takedown |
| Space / click | Lock the signal during a hack |
| Q | EMP pulse (3 charges: stuns guards for 6 s, cameras for 15 s) |
| Esc / P | Pause |

Crouch is on **C**, not Ctrl, because Ctrl+W closes the browser tab.

Touch screens get a virtual stick (left), drag-to-look (right side) and buttons for interact, crouch, sprint and EMP.

## The four missions

1. **The Infiltration** — slip into the HELIX lobby, steal the Level-1 card from the security office, reach the service elevator.
2. **Ghost in the System** — on sublevel B3, hack the surveillance mainframe (blinds every camera and unseals the chief's office), take the BLACK VEIL key.
3. **Black Veil** — breach the restricted lab and crack the data core containment.
4. **Zero Trace** — the tower locks down: red alert, cameras reboot, reinforcements arrive and a 2:30 timer starts. Reach the maintenance shaft.

## Systems

- **Detection** — guards have flashlight vision cones; suspicion fills faster up close, slower if you crouch or stand in the dark floor patches. Low cover only blocks sight when you crouch. Glass blocks movement, not sight.
- **Noise** — footsteps emit sound rings: sprinting ≈ 9.5 m, walking ≈ 2.4 m, crouching silent. Failed hacks are loud.
- **Adaptive Security** (signature mechanic) — guards remember your last known position and return to re-check it, coordinate searches in a spread pattern, react to unconscious colleagues, and the security level (Low → Elevated → High → Lockdown) widens their vision and speeds them up.
- **Hacking** — a real-time signal-lock minigame; the world keeps moving while you hack.
- **Checkpoints** — getting caught restarts the current mission; items and progress are kept.
- **Debrief** — S/A/B/C/D rank from time, detections, camera alarms, takedowns, EMP use, restarts and intel (6 classified files).

## Project layout

```
shadow_protocol/
├── index.html              the whole game (HTML, CSS, JS)
├── assets/                 character model, textures, sky
├── SHADOW_PROTOCOL_GDD.md  game design document
└── README.md
```

## Art and credits

- Character: Soldier.glb (Mixamo character and animations, from the three.js examples), recoloured for Raven and the guards.
- Textures: marble checkerboard floor, hardwood, brick and crate textures from the three.js examples.
- Sky dome and the city across the street are generated in code.
- Lobby painting: Caravaggio, *Basket of Fruit* (public domain).
- Walls, concrete, carpet, ceiling tiles, signs and screens are generated in code.
