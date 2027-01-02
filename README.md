# Pet Peeve Obliterator (v1.1)

A cathartic, 200-level browser and installable PWA stress-reliever arcade game. Blast **205 everyday annoyances**—from *The Annoying Coworker*, *Talking in Baby Voice*, and *Redrawing the Same Line and Not Getting It Right* to 40+ school nuisances and *Want to Speak to the Manager*—using **35 heavy & silly weapons**, from pebbles and water guns to glitter bombs, giant cheese wheels, unicorn stampedes, and tactical nukes.

## Game Modes

- **200-Level Campaign:** Reach each level's **total hit quota** and hit **at least one of every required annoyance icon** before the timer (shifting from green → yellow → flashing red) runs out. Watch your aim—3 consecutive misses cost **-1 second** and flash the screen red. Every 10th level features a **Chapter Boss** with its own special attacks and synthesized boss soundtrack.
- **⚔️ Endless Boss Rush:** Fight all 10 Chapter Bosses back-to-back on a countdown timer (+12s per boss KO). Each loop repeats the roster with tougher, faster bosses until time runs out, saving your **Top 5 High Scores**.
- **🦖 No Internet (Unbeatable Boss):** Take on the unbeatable *No Internet* boss in a timed survival challenge and climb the **Top 5 Survival Time & Damage Scoreboard**.
- **🧘 Free Vent Sandbox:** No timer—spawn **multiple bosses at once**, unleash **Chaos Waves (+15)**, cycle through all **10 illustrated environments**, and test any unlocked weapon freely.

## What's Inside (v1.1)

- **205 Annoyance Targets & Searchable Lore Codex:** Every target has a circular HP health ring, custom hit quips, one of 12 themed defeat sounds, and a full field dossier. Keep an eye out for shimmering **Golden VIP** targets (5x coins) and cyan **Speedsters** (2x coins).
- **35 Unlockable Weapons (Side-by-Side Arsenal):** 17 escalating **Heavy** weapons (*Pebble* → *Tactical Nuke*) and 18 **Silly** weapons (*Water Gun* → *Rainbow Glitter Nuke*) displayed side-by-side, each with its own custom-synthesized sound effect and individual **Tier 1–5 upgrades**.
- **Separate Perk Points:** Earn **⚡ +1 Perk Point every 5th level** (Lv 5, 10, 15… 100)—tracked separately from Zen Coins with a glowing HUD badge—to upgrade 8 permanent perks.
- **8 Wholesome Cooldowns:** Tap floating feel-good orbs like *Saturday!*, *Awesome Coworker*, *Someone Says Thank You*, and *Meeting Canceled!* for temporary buffs displayed on the **side of the screen with yellow countdown timers** (with a first-time pop-up explaining each boost).
- **10 Illustrated Real-World Locations:** *Office Cubicles*, *City Park*, *City Roads & Crosswalk*, *Supermarket Aisles*, *Suburban Street*, *Movie Theater*, *Airport Runway*, *Wi-Fi Server Room*, *Endless Boardroom*, and *Stormy Monday Rooftop* with shifting Day, Sunset, Twilight, and Midnight lighting.
- **Quests, Achievements & Escalating Rebirths:** Complete **6 infinitely scaling Mini-Quests** and **12 Achievements**, start fresh with **New Game**, or trigger **Rebirth x1 / x2 / x3…**—which resets coins, weapons, perks, and levels for a faster, tougher run while permanently boosting **all weapon damage by +50% per Rebirth**.
- **Full Audio & Visual Controls:** Synthesized chill level music, dramatic boss battle music, boss hit/roar effects, UI sounds, independent Music (`🎵`) and SFX (`🔊`) toggles, a **Screen Shake** toggle, and a **🏠 Save & Back to Menu** button accessible from every mode.

## Install as an App (PWA)

Host `index.html`, `manifest.json`, `sw.js`, and `icon.svg` together on GitHub Pages (or any HTTPS static host), then tap **📲 Install App** on the starting screen—or use **Add to Home Screen** in Safari/Chrome—to play full-screen on iPhone, Android, Mac, or Windows with offline caching.

## Controls

- **Aim & Fire:** Click or hold-to-fire (desktop) / Tap with expanded touch hitboxes (mobile)
- **Switch Weapons:** Keys `1`–`6`, `Q` / `E`, Mouse Wheel, or tap the sticky bottom hotbar
- **Shortcuts:** `M` to toggle music, `Esc` to pause, `🏠` to save and return to the main menu

## Tech Stack

Self-contained **HTML5 Canvas**, **Vanilla JavaScript**, **Tailwind CSS (CDN)**, **PWA Service Worker + Manifest**, and synthesized **Web Audio API** sound effects and music—zero build step, backend, or external audio files required.
