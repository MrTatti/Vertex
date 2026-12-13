# Vertex 2.0.5: everything since 2.0.4

Released 2026-12-12. This is the first public release since 2.0.4 (2026-12-08) and carries every change
since then, including the new Vertex Online mod.

## Highlights

- **Vertex Online (new):** its own Online world, separate from your story. Join servers and private rooms
  from F8 without restarting, a server-side account with $1,000,000 to start, the phone's own bank,
  Real Estate and Vehicle Management apps, the game's garages for sale, cars kept in garages, shared
  parked cars and people, cars other players drive, organizations, jobs, text and proximity voice chat.
- **F2 Interactive Mod Menu and mod hub (new):** browse, import and toggle mods; native plugins and
  ScriptHook VI scripts load in game.
- **Graphics settings that break the picture mid-game now wait for a restart**, and memory spills that
  turned the screen into green and purple blocks ("disco") are fixed.
- **Full Low to Ultra presets plus a Recommended tier** picked from your graphics card, processor and memory.
- **Intel Arc (A and B series) and AMD driver fixes**, and a ray-traced shadow fix ported from WIESZJAKbuild.
- **Linux on AMD:** the launcher in `scripts/linux/` fixes a black world on vkd3d-proton 3.2 with RADV.

## Vertex Online (new mod, included in `mods/vertex-online`)

Joining
- F8 opens the Online page: public servers and private room codes (no IP typing, no port forwarding).
  You join in game, no restart, behind the Vertex Online loading screen.
- Online is its own world: the story's people and traffic around you are cleared when you join, and your
  story character waits, hidden and safe, where you left them (in their car if you were driving). Leaving
  Online puts you back there, at the wheel.
- You start at the Y hotel entrance, or inside your home once you own one (change it in F8).
- While you are online every other mod is locked for the session; mods that cannot be stopped mid-game
  refuse the lock and the Online page names them. Story saving is paused while you are online.
- Fair play: the server checks that you run the official Vertex 2.0.5 build and the official Online mod,
  unchanged. Older versions are told which release to get. Impossible play (teleporting, positions off the
  map, message floods) removes the player; repeated removals ban the account for a while.

Money and the phone
- An account on the server is created the first time you join (no sign-up), with $1,000,000 in the bank.
  Money and belongings live on the server; every purchase and payment is checked there.
- F8 Internet: bank (withdraw, deposit, send money to a player by name) and shops for cars, weapons and
  property. Buying asks for a second press within 6 seconds.
- The phone's own apps are switched on for your Online character: buckme (bank), Real Estate and
  Vehicle Management. The game's own cash checks (shops, game logic) see your server cash.

Real estate
- The game's 8 garages from the Real Estate app are for sale at the app's prices (Mitchel Auto Center
  $5,000 to Atlantic Court Garage $50,000), plus the Motel Room, Y Hotel Penthouse, Office and Marble Garage.
- Walk up to your garage's roller door and press E: you go into the garage's own room in the game.
  Leaving puts you back on the street. Every owner gets a private copy; let friends in from F8.
- Drive up to your garage door and press E to park the car inside (one spot per garage); leaving brings it
  out at the door with you at the wheel.
- Your properties show on the map. While you are online, the story's own property icons are hidden.
- Cars you buy are yours: F8 > Yours > Bring delivers one where you stand, with you at the wheel.

Shared world
- Parked cars and people the server keeps for everyone. Get into one of its cars to take it; where you
  leave it, it stays parked, for everyone, even after the server restarts.
- The player who has been on longest runs the people (walking, sitting, leaning) and everyone else sees
  them follow.
- Other players' cars: when someone drives, you see their car with them at the wheel.

Social
- Text chat on **Y**; proximity voice chat (mic off until you turn it on in F8 > Voice Chat, push to talk on **B**).
- Character creator in a private studio, with Jason and Lucia as bases; your look comes back when you rejoin.
- Player ids and ranks (XP for time signed in), Networks (CEO) and Motorcycle Clubs (President), jobs
  (Courier Run, Repo Job) with the game's waypoint and objective text, businesses that pay while you are
  signed in, office computers (E), name tags with rank and organization.

## Mods, menus and plugins

- **F2 Interactive Mod Menu** in the style of GTA Online's interaction menu.
- **Mod hub in the launcher:** Discover official mods (downloaded only when you click Download), import your own .zip mods, toggle them cleanly. Ctrl+R or Reload shows new official mods right away.
- **Native plugin loader:** native plugins, ScriptHook VI scripts, Kerosene/ViceHook and Menyoo-style trainers load through `F2 > Mods`.
- **Co-Op module** (by Xen) included, reachable from `F2 > Mods`.
- Mods can draw their own pages and floating labels through Vertex's menu (used by Online).

## Graphics settings

- **Restart-only settings:** ray tracing, graphics quality, upscaler and upscaler quality, scaling mode, TAA, motion blur, VSync, global illumination, sun, local and soft shadows, reflections, mirrors, subsurface scattering, volumetric lighting, water lighting and a few more now save for the next launch instead of applying mid-game. They are tagged **Restart** in the launcher and **restart** in the F10 menu. Changing them mid-game used to spill video memory: green and purple blocks, white-outs, about 3 fps.
- Every other setting (texture detail, frame cap, water quality, sharpening and the rest) still changes live.
- **Visual presets:** Low, Medium, High, Ultra and Low-VRAM now set every visual setting (before, only 11 to 17 of them) and the ray tracing mode (Low: off; Low-VRAM and Medium: reduced; High and Ultra: full).
- **Recommended tier:** scored from your actual card (RTX 20 to 50, GTX 10/16, RX 5000 to 9000, Radeon 780M to 8060S, Arc A and B), processor (Ryzen 3000 to 9000 with X3D, Intel 8th to 14th gen and Core Ultra 200S), video memory and RAM, with the reasons shown. Cards without mesh shaders or ray tracing (GTX 10/16, RX 5000) get Low with ray tracing off, marked experimental.
- Game language picker: subtitles, HUD and menus in any language the game ships, without changing Windows (takes effect on next launch).
- Classic dynamic weather option: walks all weather types on the game clock, so offline saves no longer stay stuck sunny.
- Optional: no vignette when aiming or moving fast, no lens flare.
- The launcher only shows options your card can run: DLSS, Ray Reconstruction and the DLSS 5 tab on RTX cards, Reflex on NVIDIA, DLSS Frame Generation on RTX 40/50. The frame generation multiplier offers only what the chosen generator makes.
- "Pipeline Warming at Start" now actually reaches the engine (the old toggle did nothing).

## Performance, memory and stability

- **"Disco" colours and slowdowns after several setting changes fixed:** old render targets were kept alive by stale descriptor slots, so each change could pin over 1 GB of video memory until the card spilled. They are now freed.
- No live frame reset while video memory is short, and buffer heaps keep no empty spare while spilling.
- RAM guard: when free RAM drops under 2 GB, Vertex lowers detail and holds frame resets until memory frees up.
- Kept textures capped at 512 MB (from WIESZJAKbuild).
- The VRAM guard no longer treats Vertex's own upload buffers as a spill (it was lowering detail on a half-empty 8 GB card).
- Pipeline weight: while you play, fewer workers compile shaders (less stutter once everything is compiled); the loading screen still uses them all.
- Driver shader cache fill (off by default) and trimming the driver cache when the PC is short of memory (from WIESZJAKbuild v1.1.0).
- DLSS Frame Generation: no more ghost trails behind cars (camera motion was counted twice).
- Faster pipeline loading, and shaders that hang a driver's compiler are detected, logged and skipped next time.
- RNX contributor build: RenoDX (DLSS 5) manager with a live hotkey and presets, frame generation buffer fixes, performance settings.

## Ray tracing and rendering fixes

- Ray-traced shadow fix ported from WIESZJAKbuild (fixed sampler order on NVIDIA plus corrected shadow shaders).
- Intel Arc (Alchemist and Battlemage, including the B580): night and interior shadow checkerboard fixed, ray tracing hit fix, empty ray tracing scene fix, compiler crashes on Arc avoided.
- AMD: driver fix for non-uniform texture size queries.
- Exposure histogram flicker fix.

## Controls and prompts

- Radial wheels (weapons, items, radio, emotes) follow the mouse properly, and keys 1 to 8 pick wheel slots.
- The mouse no longer acts as a held stick during free play (it drove a full-tilt right stick for minutes at a time); 1:1 mouse look is back.
- Button prompts: a controller left on the desk, a drifting stick or Vertex's own pause button no longer switches prompts to controller icons while you type. A pad only takes over when the keyboard and mouse are at rest.
- Prompts start with the device you used last time.
- PlayStation controller support improvements.
- Prompts switch live, even in open menus.
- Mouse aiming uses Free Aim without aim assist; set `VERTEX_MOUSE_AIM_ASSIST=1` to keep the assist.
- Quick taps reach the game even when a frame stalls.

## Launcher

- `settings.ini` is organised in clean groups ([Paths], [Game], [Graphics], [MemoryAndPerformance], [Controls], [TelemetryHUD], [Launcher], [Diagnostics], [EnvOverrides]); an invalid value falls back on its own without resetting the rest.
- F9 toggles the small telemetry HUD in game; F1 opens the In-Game Hub; F2 the mod menu.
- GPU detection fixed on fresh installs (before the Agility SDK is downloaded), plus display and VRAM warning fixes.
- Launch reports now carry the exact settings the game ran with.

## Known issues

- Online: the HUD, map and buckme still show $0 (your real balance is in F8 Internet); shops are on F8,
  not yet in the phone; story mission markers still show on the map while online.
- The Recommended tier is calibrated on one PC (RTX 5070, Ryzen 9 9950X3D, 32 GB = Medium with ray tracing
  reduced); reports from other hardware help.

When something looks wrong, report what you did, your GPU, resolution and settings, plus a screenshot.

## Credits

mythical - larp (GPL-3.0: live prompts, Free Aim, taps, Linux AMD fixes), WIESZJAKbuild (GPL-3.0), RootNX (RNX build), Xen (Co-Op module), ZiZc3 (VI-Patch), maximaster3557 and dengarIicdk (Arc B580 fixes), Darner, larp-frontier, ACDevkit/Kerosene, joeplenty/menyoo-dx12. Full list in the project's credits.
