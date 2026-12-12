# SHADOW PROTOCOL

## OPERATION: BLACK VEIL

GAME DESIGN DOCUMENT · VERSION 1.0

---

| Specification  | Design                         |
| -------------- | ------------------------------ |
| Genre          | Stealth Action / Adventure     |
| Camera         | Third-person 3D                |
| Platform       | Desktop and mobile browsers    |
| Mode           | Single-player                  |
| Setting        | Futuristic corporate megacity  |
| Engine         | Three.js / WebGL               |
| Visual style   | Cinematic realistic 3D         |
| Controls       | Keyboard, mouse and touch      |
| Mission length | 10–15 minutes                  |
| Target         | Complete browser-playable game |

### The story

Year 2089.

The world's most powerful technology corporation, HELIX DYNAMICS, secretly controls a global surveillance network.

Its latest project, BLACK VEIL, can predict human behavior, manipulate public information, and identify anyone considered a threat.

You play as **RAVEN**, an elite infiltration specialist who discovers that HELIX has been experimenting on an entire population.

Your mission is to infiltrate the HELIX headquarters, steal the BLACK VEIL data core, expose the corporation, and escape before the building enters lockdown.

But the building is not empty.

Security guards patrol the corridors. Cameras monitor every entrance. Automated defenses protect sensitive areas.

And the deeper you go, the more the building seems to anticipate your movements.

### The five gameplay pillars

1. **Stealth:** Avoid detection through shadows, cover and careful movement.
2. **Intelligence:** Hack terminals, cameras and electronic security systems.
3. **Tension:** Security becomes more aggressive as you progress.
4. **Exploration:** Discover hidden rooms, access codes and classified files.
5. **Consequences:** Your approach determines your final mission rating.

## 2. Mission structure

**MISSION 01 — THE INFILTRATION**

Enter the HELIX tower, bypass lobby security and locate the underground access elevator.

---

**MISSION 02 — GHOST IN THE SYSTEM**

Disable surveillance, access security terminals and obtain the BLACK VEIL authorization key.

---

**MISSION 03 — BLACK VEIL**

Discover the secret laboratory and retrieve the classified data core.

---

**MISSION 04 — ZERO TRACE**

Survive lockdown, reach the extraction point and escape with the evidence.

## 3. Core mechanics

| Mechanic    | Gameplay                                       |
| ----------- | ---------------------------------------------- |
| Movement    | Walk, sprint and crouch                        |
| Stealth     | Hide from enemy vision                         |
| Hacking     | Unlock doors and disable cameras               |
| Security    | Patrols, cameras and alarms                    |
| Objectives  | Collect access cards and classified files      |
| Combat      | Avoid confrontation; limited emergency defense |
| Progression | Unlock tools and access new areas              |
| Evaluation  | Stealth, time, evidence and detection rating   |

### The detection system

The player has a visibility and noise footprint.

- Walking produces low noise.
- Sprinting attracts nearby guards.
- Crouching reduces visibility and noise.
- Staying behind obstacles breaks enemy line of sight.
- Security cameras scan their assigned areas.
- Hacking cameras temporarily disables their surveillance.

If an enemy spots you, an alert meter rises. Breaking line of sight and reaching cover gives you a chance to escape.

## 4. Visual direction

The art direction will use:

- Dark architectural interiors.
- Reflective floors and glass surfaces.
- Blue and cyan security lighting.
- Red emergency lighting during lockdown.
- Volumetric-looking atmospheric effects.
- Realistic character silhouettes.
- Cinematic third-person camera movement.

A browser game cannot automatically match a fully optimized Unreal Engine production, so we'll prioritize believable 3D geometry, lighting, material response and atmosphere within WebGL performance limits.

## 5. Technical architecture (as built)

- `index.html` plus an `assets/` folder: Three.js r128 renderer with ACES filmic tone mapping and sRGB output, image-based lighting (room environment), an HDR city sky seen through the lobby glass, a low golden-hour sun with soft shadows, warm interior lights and drop-ceiling light panels.
- Characters: a rigged, animated human model (idle, walk, run) with a procedural crouch pose and contact shadows.
- Materials: photo textures for marble, hardwood, brick pavers and crates; code-generated plaster, block walls, polished concrete, carpet and lab tiles.
- Level data: two ASCII grids (ground-floor lobby and sublevel B3) stamped into one 56 x 19 cell world, 4 m per cell. The grid drives rendering, collision, line of sight, the minimap and guard pathfinding.
- Collision: circle-versus-box against per-cell blockers (walls, low cover, thin glass slabs, sliding doors).
- Line of sight: ray-marched through the blocker grid with height checks, so crouching behind cover breaks sight and glass does not.
- Guard AI: state machine (patrol, suspicious, investigate, alert, search, return) with breadth-first pathfinding, shared alerts, memory points and body discovery.
- Cameras: sweeping cones, tracking, alarm dispatch, disable by terminal hack or EMP.
- Audio: fully procedural Web Audio (drone, adaptive music layers that rise with alert level, footsteps, alarms, siren, hack and pickup effects).
- Touch: virtual joystick, drag-to-look and action buttons; bloom and shadows are switched off on touch devices for performance.

## 6. Level layout

**Ground floor (Mission 01)** — rainy plaza with a glass facade, the main lobby (reception desk, HELIX helix hologram, pillars, dark corners), the security office (Level-1 card, lobby camera terminal), the elevator hall and an east records room. 4 guards, 3 cameras.

**Sublevel B3 (Missions 02 to 04)** — elevator arrival, security operations room (surveillance mainframe), the chief's sealed office (BLACK VEIL key), the central hall, the BLACK VEIL laboratory (glass containment ring around the data core) and the south corridor leading to the maintenance shaft. 6 guards and 7 cameras, plus 3 reinforcements during lockdown.

## 7. Rating

Score = 1000 − 90 per detection − 70 per camera alarm − 35 per takedown − 20 per EMP − 120 per restart + 50 per intel file + a time bonus. S rank (GHOST) needs no detections and no restarts.

## 8. Roadmap

1. Skinned character models and animation clips (walk, crouch, hack, takedown).
2. Sound occlusion and footstep surfaces.
3. More hacking puzzle types (node routing, frequency matching).
4. Alternative routes: vents, a rooftop exit, optional side objectives.
5. Difficulty settings and a leaderboard.
