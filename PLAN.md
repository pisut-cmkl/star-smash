# Star Smash — Build Plan (for executing agent)

## Goal

Build a **local 2-player platform throw-fighter** in a single `index.html` using **Phaser 4** and the existing assets. Core loop: throw arcing stars, build damage `%`, knock opponents off a floating stage, win by stocks.

---

## Workspace

| Path | Role |
|------|------|
| `index.html` | Entire game (single file) |
| `assets/sky.png` | Background |
| `assets/platform.png` | Stage platforms |
| `assets/dude.png` | Fighter spritesheet (`32×48`) |
| `assets/star.png` | Projectile |
| `assets/bomb.png` | **Unused** — ignore unless extending |

**Stack:** Phaser `4.2.1` via CDN, Arcade Physics, no bundler, no npm required.

**How to run:** open `index.html` via a local static server (preferred) or file URL.

> **Note:** A complete reference implementation may already exist in `index.html`. Prefer building from this plan; use the file only to resolve ambiguity. Do not invent new systems.

---

## Game design (spec)

### Fantasy

Smash-lite local fighter:

- Stocks + damage `%`
- Knockback scales with `%`
- Blast-zone KOs
- Jump / air-jump to dodge projectiles
- Soft (one-way) platforms with hold-down drop-through

### Controls

| Action | P1 | P2 |
|--------|----|----|
| Move | A / D | ← / → |
| Jump / air jump | W | ↑ |
| Drop through soft platform | Hold S for 0.25s | Hold ↓ for 0.25s |
| Aim throw loft | Hold W or S while throwing | Hold ↑ or ↓ while throwing |
| Throw star | F | L |
| Restart (after match over) | R | R |

### Match rules

- **3 stocks** each
- `%` starts at `0`; **+10** per star hit
- Knockback magnitude: `180 + percent * 4.2`
- Launch direction: sign of star velocity X (fallback: outward from stage center)
- Launch Y: `-abs(kb) * 0.55`
- Hitstun: **220ms** (no control)
- Respawn invuln: **1500ms** (alpha flicker) — **only** invuln that blocks hits
- Friendly fire: **off**
- Throw cooldown: **700ms**
- Star lifetime: **2500ms**
- Stars break on **hard** ground only; pass through soft ledges
- Match ends when one player reaches **0 stocks**
- Show winner text + **R** to `scene.restart()`

### Stage (800×600)

1. **Hard** main platform: center `(400, 470)`, scale `(2.2, 1)`
2. **Soft** left ledge: `(150, 330)`, scale `(0.95, 0.5)`
3. **Soft** right ledge: `(650, 330)`, scale `(0.95, 0.5)`
4. **Soft** top ledge: `(400, 230)`, scale `(0.85, 0.5)`
5. World bounds expanded past screen so bodies can exit into blast zones
6. KO if past screen edge by **`BLAST_MARGIN = 80`** px (all four sides)
7. Spawns:
   - P1: `(220, 300)`, tint `0x4499ff`
   - P2: `(580, 300)`, tint `0xff5555`

### Feel tunables (keep at top of file)

```js
const GAME_W = 800;
const GAME_H = 600;
const STOCKS = 3;

const MOVE_SPEED = 200;
const JUMP_VELOCITY = -420;
const AIR_JUMP_VELOCITY = -380;

const THROW_COOLDOWN_MS = 700;
const THROW_SPEED = 380;
const THROW_ARC = -280;        // base upward velocity so throws arc
const THROW_UP_BONUS = -140;   // extra loft when holding up
const THROW_DOWN_BONUS = 160;  // flatter / downward when holding down
const STAR_DAMAGE = 10;
const STAR_LIFETIME_MS = 2500;

const KNOCKBACK_BASE = 180;
const KNOCKBACK_SCALE = 4.2;   // extra knockback per 1% damage
const HITSTUN_MS = 220;

const RESPAWN_INVULN_MS = 1500;
const BLAST_MARGIN = 80;
const DROP_HOLD_MS = 250;

// Physics (in config / fighter setup)
// gravity y = 900
// sprite dragX = 1600
// maxVelocity = (560, 1000)
```

All feel tuning must live in this constants block — no scattered magic numbers for combat/movement.

---

## Architecture

Single Phaser scene; plain functions (classes optional, not required).

```
preload → create → update
  createAnimations
  createStage          // hard + soft static groups
  createFighter ×2
  colliders / overlaps
  updateFighter (per player)
  throwStar / onStarHitPlayer / applyHit
  checkBlastZones / koFighter / respawnFighter / endMatch
  updateHud
```

### Fighter state object

```js
{
  id, sprite, tint, keys,
  facing,              // -1 or 1
  percent, stocks,
  throwReadyAt,
  hitstunUntil,
  invulnUntil,
  airJumpsLeft,        // refresh to 1 when grounded
  downHeldSince,       // timestamp or null
  dropping,            // true after hold completes
  alive,
  spawnX, spawnY
}
```

### Scene-level state

```js
hardPlatforms, softPlatforms, starGroup,
players, hudText, resultText,
matchOver, restartKey
```

Rebuild all of the above cleanly on `scene.restart()`.

---

## File layout

```
phaser-opencode/
  index.html       # entire game
  assets/          # existing PNGs only
```

Keep minimal. No npm/build/TypeScript unless explicitly requested later.

---

## Implementation phases

### Phase 0 — Scaffold

1. Create `index.html` with:
   - Phaser 4 CDN script
   - Full-viewport dark background (`#111`)
   - Centered canvas via flex on `body`
2. Game config:
   - `type: Phaser.AUTO`
   - `width/height: 800×600`
   - `backgroundColor: '#87ceeb'`
   - Arcade physics, `gravity: { y: 900 }`, `debug: false`
   - Scene hooks: `preload`, `create`, `update`
3. Confirm assets resolve from `assets/`.

**Done when:** blank sky-colored canvas boots without console errors.

---

### Phase 1 — Assets, animations, stage

1. **preload**
   - `sky`, `ground` ← `platform.png`, `star`, `dude` spritesheet `frameWidth: 32`, `frameHeight: 48`
2. **createAnimations** (guard with `anims.exists` so restart is safe)
   - `dude-left`: frames 0–3, frameRate 10, repeat -1
   - `dude-turn`: frame 4
   - `dude-right`: frames 5–8, frameRate 10, repeat -1
3. **createStage**
   - `hardPlatforms` + `softPlatforms` as `physics.add.staticGroup()`
   - Place platforms per stage spec; call `refreshBody()` after scale
4. Draw sky image centered, `setDisplaySize(GAME_W, GAME_H)`

**Done when:** stage + sky visible; animations registered.

---

### Phase 2 — Fighters + movement + soft platforms

1. **bindKeys(scene, map)** → object of Phaser keys via `KeyCodes`
2. **createFighter(scene, opts)**
   - Physics sprite at spawn
   - Tint, bounce 0, `collideWorldBounds = false`
   - `dragX = 1600`, `maxVelocity (560, 1000)`, depth 10
   - Body size `20×40`, offset `(6, 8)`
   - Return full fighter state object
3. **Colliders**
   - Each fighter ↔ `hardPlatforms` (always)
   - Each fighter ↔ `softPlatforms` with process callback `canLandOnSoft`
4. **canLandOnSoft(fighterState, sprite, platform)**
   - `false` if `fighterState.dropping`
   - `false` if `velocity.y < -10` (passing upward)
   - `true` only if `body.bottom <= platform.body.top + 12`
5. **updateFighter**
   - Skip if `!alive`
   - Detect floor via `blocked.down || touching.down`
   - Refresh `airJumpsLeft = 1` when grounded
   - Invuln alpha flicker; restore tint after hitstun
   - **Hitstun:** no control; play `dude-turn`; return early
   - Horizontal move with facing + walk anims; idle turn when still
   - Hold-down drop: start timer on grounded down; after `DROP_HOLD_MS` set `dropping`; nudge `vy` to at least 60 while dropping
   - Release down → clear `downHeldSince` + `dropping`
   - Jump on JustDown up: grounded → `JUMP_VELOCITY`; else if air jumps left → consume and `AIR_JUMP_VELOCITY`

**Done when:** both players walk, jump, double-jump; soft platforms one-way; hold-down drop-through works.

---

### Phase 3 — Stars (projectiles)

1. `starGroup = physics.add.group({ allowGravity: true })`
2. **throwStar(scene, p, time)**
   - Gate with `throwReadyAt`; set next ready to `time + THROW_COOLDOWN_MS`
   - Spawn at `x + facing*24`, `y - 2`
   - Tint owner color; depth 5; body size 14×14; gravity on
   - `vy = THROW_ARC`; add up/down bonuses if those keys held
   - `setVelocity(dir * THROW_SPEED, vy)`
   - `setData('ownerId', p.id)`
   - Destroy after `STAR_LIFETIME_MS` if still active
3. Collider: stars ↔ hard platforms → destroy star
4. Overlap: each fighter sprite ↔ starGroup → `onStarHitPlayer`
5. **onStarHitPlayer**
   - Ignore inactive star / dead victim
   - Ignore if `ownerId === victim.id`
   - Ignore if `time < victim.invulnUntil`
   - Else `applyHit` + destroy star

**Done when:** arcing throws, aim loft, cooldown, no self-hit, stars die on main stage only.

---

### Phase 4 — Combat (%, knockback, hitstun)

1. **applyHit(scene, victim, star, time)**
   - `percent += STAR_DAMAGE`
   - `hitstunUntil = time + HITSTUN_MS`
   - `dirX = sign(star.body.velocity.x)` or outward fallback
   - `kb = KNOCKBACK_BASE + percent * KNOCKBACK_SCALE`
   - `setVelocity(dirX * kb, -abs(kb) * 0.55)`
   - Flash white tint; restore after short delay if still past hitstun
   - Camera shake if `percent >= 60` (e.g. 90ms, intensity ~0.007)

**Done when:** hits raise % and launch farther at high %; brief control lockout.

---

### Phase 5 — Blast zones, stocks, respawn, match end

1. Expand physics world bounds, e.g. origin `(-400, -400)`, size `(GAME_W+800, GAME_H+800)`
2. **checkBlastZones** each update: if fighter outside screen ± `BLAST_MARGIN` → `koFighter`
3. **koFighter**
   - `stocks -= 1`
   - Camera shake stronger (e.g. 150ms, ~0.012)
   - Destroy all live stars owned by this player
   - If `stocks <= 0`: `alive = false`, disable body, `endMatch(otherId)`
   - Else `respawnFighter`
4. **respawnFighter**
   - Reset `%`, air jumps, hitstun, drop state
   - `invulnUntil = now + RESPAWN_INVULN_MS`
   - Short throw lock (~250ms)
   - Reset facing toward center-ish from spawn side
   - `enableBody` at `(spawnX, spawnY - 50)`, zero velocity, restore tint/alpha
5. **endMatch(winnerId)**
   - `matchOver = true`
   - Show centered result: `P{n} Wins!\nPress R to restart`
   - Zero velocities on living fighters
6. **update** early-out when `matchOver`; on JustDown R → `scene.restart()`

**Done when:** KOs on all edges; 3 stocks to win; R full reset.

---

### Phase 6 — HUD + polish

1. Top-left HUD (monospace ~18px, semi-opaque white bg, depth 100):
   - Per player: `P#` + stock icons (`●` filled / `○` empty) + floored `%` + throw ready glyph (`★` ready / `·` cooling)
2. Bottom control legend (~12px), centered, depth 100
3. Result text centered, larger, depth 200, hidden until match end
4. Invuln flicker: `alpha = 0.4 + 0.35 * sin(time / 35)`
5. Depth ordering: stars 5, fighters 10, HUD 100, result 200

**Done when:** HUD tracks stocks/%/cooldown live; UI readable on sky.

---

### Phase 7 — QA checklist

- [ ] P1 and P2 controls independent and correct
- [ ] Soft platforms: land from above only; pass from below
- [ ] Drop-through only after holding down **250ms** while grounded
- [ ] Stars pass soft ledges; break on hard main stage
- [ ] No friendly fire
- [ ] Respawn i-frames block hits; jumping alone does **not** grant i-frames
- [ ] Jump + air jump dodge projectiles by movement only
- [ ] Hitstun blocks input for ~220ms
- [ ] Higher % → stronger knockback
- [ ] KO works left/right/top/bottom blast zones
- [ ] 0 stocks ends match; winner text shows correct player
- [ ] R restarts cleanly (stocks, %, stars, HUD, input)
- [ ] All combat/movement feel values come from top constants
- [ ] No console errors on boot or restart
- [ ] `bomb.png` not required / not loaded

---

## Out of scope

Unless the user explicitly asks later:

- Online multiplayer / rollback netcode
- CPU / AI opponent
- Using `bomb.png`
- Sound/music
- Menus beyond in-match HUD + win text
- Mobile touch controls
- TypeScript, bundler, npm project structure
- Balance redesign beyond the tunables block

---

## Success criteria

Opening the game yields a playable local 2P match that matches this design:

1. Both players can move, jump, air-jump, drop through soft platforms, and throw arcing stars
2. Hits apply `%`, hitstun, and scaling knockback
3. Blast-zone KOs reduce stocks and respawn with i-frames
4. Last player with stocks wins; **R** restarts the match
5. Code is single-file, readable, and tunable from the constants block only

---

## Suggested execution order for the agent

1. Phase 0–1 (boot + stage)
2. Phase 2 (movement) — manual test
3. Phase 3–4 (throw + hit) — manual test
4. Phase 5 (stocks/match) — manual test
5. Phase 6 (HUD)
6. Phase 7 full QA pass
7. Stop. Do not commit unless asked. Do not add extras.

---

## Handoff prompt (copy-paste for another agent)

```text
Implement Star Smash per PLAN.md in this repo.

- Single-file Phaser 4 local 2P throw fighter in index.html
- Use existing assets only (sky, platform, dude, star)
- Follow phases 0–7 in order; pass the QA checklist
- Keep all feel numbers in the top tunables block
- Do not add multiplayer, AI, sound, bundler, or bomb.png usage
- Do not commit unless I ask
```
