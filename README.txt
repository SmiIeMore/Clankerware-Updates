Clankerware ΓÇö external over-the-wall ESP overlay for Counter-Strike 2 (offline bots / testing only)

QUICK START
1. Keep this whole folder together. Do not move Clankerware.exe away from the files beside it.
   Every launch automatically pulls the latest view.exe, offsets, driver files, README and launcher from
   https://github.com/SmiIeMore/Clankerware-Updates (view.cfg is never overwritten, so your settings stay).
2. Start Counter-Strike 2 and join an OFFLINE Practice with Bots match.
3. Double-click Clankerware.exe. Approve the Windows administrator prompt (UAC).
   - On first run it may update Windows driver security settings; if it tells you to reboot, reboot and run it again.
   - It decodes and runs kdmapper, maps cs2k.sys, then launches view.exe.
4. In game:
   - F7 opens/closes the interactive settings menu (mouse works while game stays focused).
   - Click any keybind row (Aim key, Trigger key, Bhop key), then press the key or mouse button you want.
     Esc cancels; Backspace/Delete sets it to None.
   - Use the Search bar under the tabs to find any feature instantly across all tabs; click it and type.
   - F8 toggles the ESP master switch.
   - F9 exits.

FEATURES
- Kernel-only read transport (cs2k.sys mapped with kdmapper; no usermode memory reads, no OpenProcess handle to cs2.exe).
- Map collision files (map_*.cwmap) power real wall radar geometry and read-only line-of-sight visibility checks.
- New extras: full loadout line, AIR/DUCK/PLANT flags, tiered dropped gear, projectile timers/radii, radar elevation /
  bomb radius / zoom-pan keys, per-weapon profiles, aim toggle/curves, standalone RCS, quick-stop, HUD layout editor,
  named config profiles, themes/fonts/outline, keybind conflict detector, tooltips.
- Sticky target aim mode (default on): keeps the current target while the aim key is held; if it dies, aim does not
  switch to another target until you release and press the aim key again.
- ESP: boxes/corners/fill, skeleton, head circle, name/bot tag, distance, weapon/ammo, ping, health/armor bars, flags, tracers, off-screen arrows, health colors, velocity arrows.
- Tier 1: FOV circle, aim target indicator, 2D rotating radar (camera-aligned), spectator list, custom crosshair, watermark/FPS, economy panel.
- Tier 2: bomb timer + defuse countdown + site, round/match HUD, economy/score/ping panel, aim-punch indicator, world ESP with per-kind toggles (dropped weapons, utility/items, C4 marker, smoke, molotov, flash, HE, decoy, inferno), trajectory preview.
- Customization: F7 Colors tab (RGB picker + 16 presets for 22 ESP colors: enemy/team/box, skeleton, name, distance, weapon, tracers, health, armor, offscreen, radar, FOV, aim, crosshair, HUD, items, projectiles, trajectory, bomb) plus line widths, fill alpha, tracer origin, label scale, health bar width, crosshair size/gap/width/dot, radar dots/team, HUD scale, aim deadzone/FOV width, RCS axes, trigger scoped-only.
- Movement: Auto Bhop (hold jump key; Space by default) that presses jump on every landing (ground polled at ~1 ms, works on ramps/slopes and at any speed). Humanize timing, jitter, miss chance and min-speed are optional in the F7 Movement tab and off by default.
- ESP shows all enemies across the whole map by default (spotted-only and max distance off); dropped weapon/world markers scale with distance.
- Aim assist is ON by default on Mouse4 with fast lock-on defaults (head bone, no spotted/distance limit, no humanize); tweak in F7 Aim. Triggerbot/RCS remain opt-in OFF. Aim is frame-rate independent with sticky target, configurable lead time and FOV-correct RCS.
- Optional Anti-flash (covers white flash overlay up to 100% strength via dark layer; ESP stays visible) and See-through smoke (smoke rings + highlighted enemies inside smoke) in Visuals.
- Bomb ESP: planted/dropped C4 marker with site + timer/defuse countdown, and C4 carrier/planter highlight with PLANTING C4 label.
- Hostage ESP: ground hostage box/circle/label + radar marker, and persistent HOSTAGE CARRIER outline/tag on the player carrying a hostage (toggle/color in World/Colors).
- Search bar under the menu tabs filters all features live across every tab.
- Radar objects: top-down footprints for props/cars/doors/objects drawn on the rotating radar from read-only kernel entity collision data (toggle "Radar objects / walls" in World).
- Keybinds: click a key row, then press any key/mouse button (Esc cancels, Backspace/Delete = None).
- High-refresh rendering: overlay paces to your monitor refresh (e.g. 240 Hz) by default; F7 -> Misc -> "FPS cap (0 = monitor)" overrides.
- Config is saved from the menu (Save Config) next to view.exe.

REQUIREMENTS / NOTES
- Windows 10 2004+ / Windows 11, x64. Admin rights required.
- CS2 build must match offsets.txt (currently build 14202). If the game updates, offsets must be refreshed or ESP exits with a build-mismatch error.
- If the game runs in exclusive fullscreen the layered overlay may be hidden; use Fullscreen Windowed or Windowed.
- FACEIT / other anti-cheat: Clankerware tries to stop the FACEIT kernel driver once if loading is blocked (0xc0000022 / 0xc000009a). Do not run FACEIT-protected services while using this.
- Windows Defender may flag driver-loading activity. Clankerware adds exclusions for its own folder and temp working folder on first run.
- The mapped driver stays loaded until Windows reboots. Reboot to unload.
- Offline bots only. Do not use on online/VAC-secured matches.

FILES
- Clankerware.exe          launcher (auto-elevates, loads kernel driver, starts overlay)
- view.exe                 overlay + ESP renderer
- view.cfg                 config (kernel transport, through-wall ESP enabled)
- offsets.txt              game offsets for CS2 build 14202
- cs2k.sys                 read-only kernel memory driver
- kdmapper.b64             encoded kdmapper loader
- msvcp140.dll / vcruntime140.dll / vcruntime140_1.dll   runtime for the loader
- README.txt
