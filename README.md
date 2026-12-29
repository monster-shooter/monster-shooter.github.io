# Monster Shooter

A top-down arena shooter. Move with **WASD**, aim with the mouse, and survive
**25 waves** of green monsters, blobby bosses and one very angry final boss —
all in a single self-contained HTML file (music included, no build step, no
dependencies).

**Play it here:** <https://monster-shooter.github.io>

## Controls

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` / Arrow keys | Move |
| Mouse + Left click / `Space` | Aim & fire |
| `Q` | Dash (2.5s recharge) |
| `R` | Reload (Glock holds 20 rounds — you must press R yourself) |
| `H` | Use a stored medkit (heals 1 heart) |
| `ESC` | Pause |

## Gameplay

- **25 waves** with a boss ladder along the way:
  - **Wave 7** — SPIKY, POINTY AND SHARPY (mini boss)
  - **Wave 10** — THE TANKER (lobs bombs that can be shot down)
  - **Wave 13** — THE BOMBER (drops bomb volleys that can be shot down)
  - **Wave 17** — COMMANDER (summons reinforcements from the borders — 5 on CHILL, 10 on NORMAL, 15 on BRUTAL)
  - **Wave 20** — GENERAL (fires homing missiles — each missile costs 2 hearts and can be shot down)
  - **Wave 25** — THE JUGGERNAUT (final boss)
- **Three difficulties** — `CHILL` / `NORMAL` / `BRUTAL`. Difficulty changes
  enemy speed, HP and counts, how tightly zombies surround you, how well they
  lead your movement and dodge bullets, and how many allies the bosses bring.
  - On **CHILL** zombies chase you directly.
  - On **NORMAL** and **BRUTAL** zombies fan out into slots all around you,
    lead your movement and close in together on foot. They never dash — they
    simply walk in from every side and hit you on contact. BRUTAL closes in
    tighter and faster.
  - Only bosses lunge (in turns, capped by how many of them are alive).
- **Zombie blasts** — when a bomb zombie explodes (shot by you or reaching
  you) it kills every nearby zombie in its blast radius, damages bosses, can
  chain-react into other bomb zombies, and costs you 1 heart if you are close.
- **Ammo is manual** — the Glock keeps an infinite reserve but never
  auto-reloads; when the 20-round magazine runs dry, press **R**.
- **Weapon drops** (rare ones stay rare):
  - **Medkit** — stored in your pack; press **H** to restore one heart
  - **Machine Gun** — 150 rounds of fast fire
  - **Shotgun** — 18 shells of pellet spread
  - **Freeze** — stops every monster for 5 seconds
  - **Sniper** (slim blue rifle) — slow, huge shot that pierces everything
  - **Flamethrower** — sprays a close-range stream of fire; it runs on a fuel
    bar that drains while you hold fire instead of counting rounds
- **Bosses and bombs** — the GENERAL's homing missiles take 2 hearts (and can
  be shot down), TANKER and BOMBER bombs can be intercepted with bullets, and
  bombing a bomb zombie clears the zombies around it. The **codex** unlocks
  entries as you encounter monsters, and stats (best wave, runs, kills) are
  saved locally.

## Custom game

Press **CUSTOM** (bottom right) for a no-waves sandbox: spawn any monster from
the left bar and take any drop from the right bar. Kills there don’t count
toward your stats.

## How to run

Open `index.html` in any modern browser — that's it. No server required.

## How to publish (GitHub Pages)

The folder `monster-shooter.github.io` **is** the site:

1. Create a GitHub repository named exactly `monster-shooter.github.io`.
2. Push everything in this folder to the `main` branch:
   ```
   git init
   git add .
   git commit -m "Monster Shooter"
   git branch -M main
   git remote add origin https://github.com/<your-user>/monster-shooter.github.io.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch →
   `main` / `/ (root)** → Save.
4. The game goes live at `https://<your-user>.monster-shooter.github.io`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game (HTML + CSS + JS + soundtrack in one file) |
| `icon.png` | Browser-tab icon — the in-game soldier sprite facing right (transparent background) |
