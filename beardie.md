# Beardie Feast — Game Recreation Prompt

Build a mobile-first HTML5 Canvas game called **Beardie Feast** in a single `.html` file. The player controls a bearded dragon in a top-down desert survival game, eating bugs, dodging predators, and managing thermal energy. It must work on **iOS Safari** (no `ctx.ellipse()`, no Google Fonts, clamp `devicePixelRatio` to max 2).

---

## PLATFORM & RENDERING

- Single HTML file with inline CSS and JS — no external dependencies
- HTML5 Canvas (`2d` context), full-screen fixed positioning
- iOS Safari compatible: `<meta name="apple-mobile-web-app-capable">`, `viewport-fit=cover`, `touch-action:none`, `user-scalable=no`
- Canvas scaled by `devicePixelRatio` (clamped to 2 max)
- Use `ctx.arc()` for all circles — never `ctx.ellipse()`
- Prevent all default touch behaviors: `touchmove` preventDefault on `document`
- Game loop via `requestAnimationFrame`, delta-time capped at 50ms

---

## WORLD

- 2400×2400 pixel scrolling world with sandy desert background (`#c9a96a`)
- Camera smoothly follows the player (`lerp` at 0.08)
- Camera clamped to world bounds
- Decorations: ~35 rocks (rotated, colored), ~50 grass tufts (stroke-drawn blades), ~70 pebbles
- Border drawn as a thick stroked rectangle
- Subtle sand patches: large faint circles at grid intervals

---

## PLAYER — Bearded Dragon

### Appearance
- Deep red/orange body with grey-blue patches (based on a real red/orange bearded dragon)
- Cream-colored legs with orange banding, tiny toes drawn as short strokes
- 4 legs with walk-cycle animation (sinusoidal offsets at different phases)
- During dash: legs swing wider (14px vs 8px) and animate 3× faster
- Prominent beard spikes along body sides and head cheeks (triangular shapes)
- Head with dark eyes (specular highlights), nostrils, and a mouth line
- Tail: quadratic bezier curve with segmented banding, sways while moving
- Body has scattered scale-pattern dots and grey-blue patches overlaid
- Player **grows** with each bug eaten: `drgSize = min(2.0, 1.0 + totalBugsEaten * 0.012)` — canvas `scale()` applied to entire dragon draw
- When cold (thermal=0): body turns duller/cooler tones, dragon shivers (rapid x-offset oscillation)

### Tongue
- Pale peach color (`#f0b8a0`), rounded tip (not forked) — 4px wide stroke with `lineCap='round'` and a 3px filled circle at the tip
- 50px max range, extends at 300px/s, retracts at 450px/s
- Tongue button (red, bottom-right area, 78px circle)
- 0.15s cooldown between uses
- Catches critters on contact (18px radius, 22px for tarantulas)

### Movement
- Virtual joystick (bottom-left, 150×150px zone, 130px base, 54px knob)
- Touch-driven with identifier tracking for multitouch
- Also supports WASD/arrow keys
- Max speed: 3 (normal), 1.2 (cold), 12 (dashing)
- Turning rate: 0.25 normal, 0.4 while dashing — applied as `angle += diff * rate`
- Knockback system: `knockVx/knockVy` applied additively, decays at 0.88/frame

### Death Animation
- Dragon flips upside down (rotation → PI over 1 second)
- Eyes become white X marks
- Body flattens (Y-scale reduces 30%)
- Fades out (globalAlpha decreases)
- 2-second animation before game-over screen

---

## HEALTH SYSTEM

- 100 HP max, displayed as a gradient bar in the HUD
- Damage sources (all apply knockback):
  - Cactus collision: 15 damage, 12px/frame knockback
  - Snake bite: `enemyDmg(15)` (reduced by size), 10px knockback
  - Hawk grab: `enemyDmg(12)` on grab, `enemyDmg(3)` tick damage every 0.25s while carried
  - Hawk+cactus collision while carried: 30 damage, 18px knockback
- i-frames: 1.0s after most hits, 0.3s after hawk grab — player flashes white during i-frames
- Healing: bugs heal 2 HP, superworms heal 4 HP, tarantulas heal 6 HP
- Damage reduction from size: `enemyDmg(base) = max(1, round(base * max(0.4, 1 - (drgSize-1)*0.6)))` — at max size, take only 40% damage from hawks/snakes

---

## THERMAL ENERGY SYSTEM

- 100 max, displayed as an orange/red gradient bar in HUD
- Drains: 15 per dash, 2/sec while moving
- When empty: player is "cold" — movement slows to 1.2, can't dash, dragon turns dull and shivers
- Recharge: walk onto a basking rock (auto-activates if thermal < 100, with 2s immunity after leaving)
- Basking takes 4 seconds with circular progress indicator
- Player can **turn while basking** using joystick to aim dash direction (golden arrow indicator shown)
- Player can **dash off basking rock early** at any time by pressing dash
- On completion or early exit: small launch dash (0.8× duration, 0.6× speed, 35px displacement)

---

## BASKING ROCKS

- **16 rocks** scattered across the map, not too close to cacti or spawn point
- **Irregular shapes**: 7–10 random vertices per rock, connected by quadratic bezier curves (stored as `{a: angle, r: radiusFactor}` points at generation)
- Very large: 138–188px wide, 100–138px tall
- Gradient fill from light sandstone to dark edges, with crack lines, surface highlights, and a ☀ icon
- Hitbox: `rock.w * 0.55 + 18` pixels from center

### Sun-Beam Halo Effect (while basking)
- 12 golden light beams radiating outward, slowly spinning (`Date.now()/4000`), pulsing length
- Radial gradient from warm gold center to transparent edges
- Beams grow with charge progress
- Inner warm glow circle + 4 floating sparkle particles orbiting
- Circular progress ring above dragon head showing charge %

---

## OBSTACLES — Cacti

- 25 saguaro-style cacti with arms, spines, and ridges
- Green gradient body with vertical ridge lines
- 1–3 arms per cactus with rounded tops
- Spine details along edges
- Hit radius: 18px + 22px player radius
- 15 damage on collision with knockback

---

## PREY — Critters

- Maintain 12 critters alive at all times, respawn near player (100–350px away)
- AI: alternates between `'m'` (moving) and `'p'` (paused) states with random timers
- Flee from player when within 100px

### Cricket
- Dark brown body (6px radius) + head (4px), antennae (2 strokes), 3 pairs of legs with walk animation
- Hind jumping legs (thicker, curved bezier strokes)
- Speed: 0.6–1.6, worth 10 pts

### Roach
- Slightly larger (7px), darker brown, same leg structure but no jumping legs
- Speed: 0.4–1.1, worth 10 pts

### Superworm
- 6-segment body drawn as connected circles with wave motion
- Golden/amber coloring, alternating segment shades
- Dark head with tiny eyes
- Speed: 0.3–0.8, worth 25 pts

### Tarantula
- Large hairy spider: 8px abdomen + 6px cephalothorax
- 4 pairs of legs with walk animation (2px strokes, quadratic curves)
- Hair texture dots on abdomen
- 8 eyes in 2 rows (larger front pair with amber shine)
- Dark fangs below eyes
- **2 HP**: first tongue hit damages it (wound mark slash drawn, flees at speed 3), second hit catches it
- Speed: 0.8–1.8, worth 40 pts, heals 6 HP
- **Grants Venom Dash** for 5 seconds on eat

### Bug Squish
- Running over bugs (within 18px, without tongue) squishes them — no points scored
- Leaves a splat stain on ground that fades over time (colored by bug type)

---

## VENOM DASH (Tarantula Power-Up)

- 5-second duration after eating a tarantula
- Purple aura ring pulses around dragon (`rgba(140,60,200,...)`)
- Dash trail turns purple instead of blue
- While dashing with venom active: colliding with a snake head (within 50px) **kills the snake** — 75 bonus points, purple particle burst

---

## ENEMIES

### Rattlesnakes
- **200% scaled** (all radii, segment spacing, head features multiplied by 2.0)
- 20 segments, 14px spacing between segments
- Follow-chain physics: each segment follows the previous, maintaining distance
- Diamondback pattern: alternating tan (`#8a7040`) / brown (`#5a4028`) segments with diamond overlay dots
- Dark lateral stripe dots on each side
- Triangular head with heat pit dots, amber slit-pupil eyes with dark pupils
- Flickering forked red tongue (shown when `sin(time/180) > 0.2`)
- Rattle: last 3 segments drawn as cream/tan rounded shapes
- AI: alternates between `'wander'` and `'chase'` states, slither physics (sinusoidal angle offset)
- Speed: 2.2–3.5
- Spawn every **2–4 seconds**, up to 4 on screen
- Bite: `enemyDmg(15)` damage at 60px range, with 1.2s hit cooldown per snake
- Despawn when >800px from player

### Hawks
- Massive raptor with detailed rendering:
  - 80px wings per side with bezier-curved leading/trailing edges
  - 9 individual primary flight feather quill lines per wing
  - Covert feather bar highlights across wing surface
  - Wing gradient: warm brown → dark brown at tips
  - Fan-shaped tail with banding and white tip edge
  - Muscular brown body (13px) with feather texture
  - Fierce white head (10px) with angry brow ridges (thick angled strokes)
  - Piercing golden eyes with amber iris, dark pupil, specular highlight
  - Hooked raptor beak with gradient (gold → dark tip), nostril dot
  - Yellow-scaled legs with 3-talon claws per foot — only shown when `altitude < 0.4`
- Wing flap animation: `sin(phase) * 0.22` modulating wing bezier control points
- **Wing-shaped shadow** on ground (not circular) — grows as hawk descends
- Shadow only — no red warning indicator

#### Hawk Behavior (Phase State Machine)
1. **Approach**: flies toward target at speed 7, shadow lerps toward swoop point
2. **Swoop**: altitude decreases at 3.0×/sec, lerps toward target. Grabs player on ANY contact while `altitude < 0.3` and within 55px (not just at ground level)
3. **Carry**: altitude rises to 0.15, moves at 3.5 speed. Deals grab damage + tick damage. Checks cactus collisions (30 damage + drop). Auto-drops after 2.0s
4. **Flee**: altitude rises toward 1.0, flies away at speed 6, despawns at >800px

- Targets player (70% chance) or a snake (30% if snakes exist)
- Killing a snake: 50 bonus points
- Spawn every 10–18 seconds, max 1 on screen

#### Hawk Screech Sound Effect (Web Audio API)
- Plays on spawn — no external audio files
- Layered: sawtooth oscillator (2800→1200 Hz descending), square wave harmonic (3600→1600 Hz), bandpass-filtered noise burst at 2500 Hz
- ~0.5 second duration, all with exponential gain decay

---

## ESCAPE FROM HAWK (Dash Spam)

- When grabbed: **mash the Dash button 3–5 times** (random per grab) to break free
- Works even when cold / no thermal energy
- Each press spawns blue particles
- "MASH DASH!" text with bouncing animation + circular progress ring shown above dragon
- On escape: flung away with knockback + 0.8s i-frames

---

## BURROW SYSTEM

- Available only when cold (thermal = 0)
- Dash button transforms: label changes to "Burrow!" (brown styling), or "Rise!" (green styling) when burrowed
- State machine: `none` → `digging` (0.5s) → `burrowed` → `rising` (0.4s) → `none`

### Digging Animation
- Dragon squashes flat vertically (scaleY reduces to 0.15)
- Dirt mound grows (half-circle arc above ground)
- Dirt particle spray (5 random particles flying upward)
- Pebbles on mound surface

### While Burrowed
- Dragon hidden, only dirt mound visible
- **Immune** to all damage (snakes, hawks, cacti)
- Can't move, eat, or use tongue

### Rising Animation
- Dragon un-squashes, mound shrinks
- Dirt puff particles
- 0.8s i-frames on emergence

---

## THREAT DISPLAY

- **Unlocks after eating 10 bugs/worms total** — button shows countdown before unlock
- Separate button (64px circle, top of right button stack), keyboard shortcut: T
- 2.5 second duration, 12 second cooldown (button shows remaining seconds)

### Visual Effect
- Jet-black beard pouch: large curved shape extending below and above the head area, filled `#0a0a0a`
- Scaly bump texture on beard (random dark circles)
- Beard spikes turn dark, grow larger (9 spikes vs normal 7), extend further
- Head spikes also darken and extend
- Mouth gapes open showing pink (`#cc3050`) with pale tongue visible
- Body appears slightly wider (extra faint circle overlay)

### Gameplay Effect
- **Scares snakes**: within `120 * drgSize` pixels — forces them to flee at speed 4 for 3 seconds
- **Scares hawks**: within `300 * drgSize` pixels — if in approach or swoop phase, forces them to flee
- Player slows to 30% speed during display

---

## HUD

- Top of screen (respects safe-area-inset-top)
- Top row: 3 pill-shaped counters (Bugs, Worms, Score) with dark translucent backgrounds + backdrop-blur
- Bottom row: 2 bars (Health, Thermal 🔥) — 130px wide gradient fill bars

## CONTROLS (Right Side Button Stack)

From top to bottom:
1. **Threat!** button (64px, dark/brown when ready, greyed when cooling down, shows countdown)
2. **Tongue!** button (78px, red)
3. **Dash!** / **Burrow!** / **Rise!** button (78px, blue/brown/green depending on state)

---

## SCREENS

### Start Screen
- Dark overlay with blur, title "🦎 Beardie Feast"
- Description paragraph
- Hint icons row: Move, Eat, Dash, Bask, Burrow, Ouch, Danger, Power, Threat
- Green "PLAY" button

### Game Over Screen
- Dark overlay, "Game Over!", final score (large), critter count, green "PLAY AGAIN" button

---

## PARTICLE SYSTEM

- Array of `{x, y, vx, vy, life, r, col}` objects
- Spawn 8 particles per event, random velocity (-3 to 3), life decays at 2.5/sec
- Drawn as circles with `globalAlpha = life`, radius shrinks with life
- Used for: damage (red), eating (brown/gold), venom kills (purple), burrowing (tan), hawk escape (blue)

---

## TECHNICAL NOTES

- All rendering is canvas-based, no images or sprites
- Use `ctx.arc()` for all circles (iOS compatibility)
- Defensive `devicePixelRatio` clamping: `Math.min(window.devicePixelRatio || 1, 2)`
- Touch events use `{passive: false}` and `preventDefault()`
- Multitouch: joystick tracks its own touch identifier, buttons use separate touch handlers
- Game state fully resets on replay (all arrays cleared, all variables reset)
- No `localStorage` — all state is in-memory
- Delta time capped at 50ms to prevent physics jumps on tab-switch
