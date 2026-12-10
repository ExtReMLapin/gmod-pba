# Physically Based Audio (PBA)

> [!TIP]
> **Install:** subscribe on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3836359016) and you are done (PBA Light).
> For the full version (Steam Audio), also put `gmcl_pba_win64.dll` and `phonon.dll` from the
> [latest release](https://github.com/ExtReMLapin/gmod-pba/releases/latest) into `garrysmod/lua/bin/`: details in [Install](#install).

[Video demo](https://www.youtube.com/watch?v=dOlQGudU47M)

(small subset of features showcased here)

Sound in Garry's Mod goes straight through walls. PBA makes it travel the way it would in
a building: through doors, corridors and windows. If a gunshot happens in the next room and the
door is on your right, you hear it on your right, muffled; the wall in front of you only lets a
dull rumble through.

Pure Lua, server + client. An optional native module (Windows x64) adds Steam Audio rendering:
HRTF, simulated reverb and echoes, Doppler (see [below](#optional-native-backend-steam-audio)).

## Install

> [!IMPORTANT]
> The DLLs are **not** in the repository nor in the Workshop item: they are only in the release assets.

**PBA Light (pure Lua): subscribe on the Steam Workshop**, nothing else to do:
[Physically Based Audio on the Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3836359016).
The Workshop keeps it up to date.

**PBA full (Steam Audio rendering: HRTF, simulated reverb, echoes, Doppler)** is the Workshop addon
plus two DLLs that the Workshop cannot ship. Windows 64-bit only:

1. Subscribe to the Workshop addon above (the DLLs need its Lua).
2. Download `gmcl_pba_win64.dll` and `phonon.dll` from the
   [latest release](https://github.com/ExtReMLapin/gmod-pba/releases/latest) (the two files of its
   assets list; the source code of this repository does not contain them).
3. Close the game, then copy both files into `garrysmod/lua/bin/` of your Garry's Mod folder
   (Steam > right click Garry's Mod > Manage > Browse local files; create `lua/bin` inside
   `garrysmod` if it does not exist). For example `...\steamapps\common\GarrysMod\garrysmod\lua\bin\gmcl_pba_win64.dll`.
4. Start the 64-bit game (`gmod_win64.exe`, Steam's 64-bit launch option), not the 32-bit `gmod.exe`.
   The Steam Audio tab of the PBA menu says whether the module loaded.

On a new release, replace both files again (the game closed): the Workshop updates the Lua only, and
the console tells you when a newer module is out. To build the DLLs yourself, see
[below](#optional-native-backend-steam-audio).

## What it does

- **Paths through openings.** Rooms and doorways come from the map's own areaportals; maps
  without them (most Workshop maps) get a probe graph built once in the background and cached.
- **Several paths.** Two open doors give two directions. Close paths are merged into one voice to
  avoid phasing.
- **Doors.** Open, half-open or closed, with the loss of the door's material.
- **Long detours.** A path much longer than the straight line, or winding round many corners,
  still carries sound: hard corridor walls guide it round the corners by reflections (a few dB a
  corner, not the 7-8 dB of an edge's diffraction), and it arrives scattered (`pba_diffuse`):
  reverberant, its direction blurred, absorbed a little by the walls along the way.
- **Walls and props.** Loss depends on the material and the thickness crossed (concrete, brick,
  wood, metal, glass, plaster…). Props block too, and sound bends round them: a can does nothing,
  a car a little, a container a lot.
- **Loud sounds stay loud.** Gunfire and explosions get through a concrete wall, muffled;
  footsteps and voices don't.
- **Looping sounds** (vehicles, fire, alarms) are muffled in place. They and other addons'
  radios glide to each update (level, muffling, direction) instead of stepping as you walk
  (`pba_continuous_ramp`), and their muffling does not flicker near a threshold
  (`pba_lp_hyst_db`).
- **Open spaces are untouched**: with a clear line of sight, the sound is exactly vanilla.

The full feature list, Light and full version side by side with their options, is in
[FEATURES.md](FEATURES.md).

## How it works

Every sound is intercepted (`EntityEmitSound`). Sounds born on the client (bullet impacts,
footsteps…) are handled right there. Sounds born on the server are relayed only to the players
who have a wall between them and the source (about 25 bytes per sound); everyone else hears the
original. The client computes the paths to its own ears and replays the sound at the opening it
comes from, with the volume the engine would have given it over the full path, a low-pass DSP
preset, and the losses of what it crossed.

## Console variables

Server (admin, replicated):

| Convar | Default | |
|---|---|---|
| `pba_enable` | 1 | 0 = exact vanilla behaviour |
| `pba_loops` | 1 | Handle looping sounds |
| `pba_predicted_names` | 1 | Multiplayer: a player is left out of a sound made on him only when his own client plays that name itself (weapon shots); his flashlight and the like are sent to him. 0 = old rule |
| `pba_trans_props` | 1 | Props obstruct sound |
| `pba_probes` | 1 | Probe graph on maps without areaportals |
| `pba_max_paths` | 3 | Paths kept per sound |
| `pba_merge` | 1 | Merge paths into one voice |
| `pba_diff_freq` | 500 | Diffraction reference frequency (lower = gentler doors) |
| `pba_trans_scale` | 1 | Multiplier on wall losses |
| `pba_fullscale_db` | 90 | Lower = loud sounds get through walls more |
| `pba_compat_auto` | 1 | Turn off Sound Muffling Effect while PBA is on |

Safety limits (beyond each, the sound is simply left to the engine):

| Convar | Default | Side | |
|---|---|---|---|
| `pba_relay_rate` | 80 | server | Relayed sounds per second per player (burst 1 s) |
| `pba_loops_max` | 64 | server | Loops / long sounds followed at once |
| `pba_loops_max_cl` | 32 | client | Long sounds born on the client followed at once |
| `pba_streams_max` | 16 | client | Other addons' 3D radios processed at once |
| `pba_max_anchors` | 48 | client | Invisible entities used to replay sounds on their channel |
| `pba_update_interval` | 0.25 | client | Seconds between re-evaluations of loops and radios |
| `pba_debug_max` | 48 | client | Sources drawn by the debug overlay |
| `pba_native_max_voices` | 64 | client | Sounds played at once by the native module |
| `pba_native_mem_mb` | 512 | client | Memory for decoded sounds (least recently played dropped first) |
| `pba_native_file_mb` | 48 | client | Largest sound file the native module decodes |
| `pba_native_props_max` | 64 | client | Props in the Steam Audio scene |

All the other acoustic constants are convars too (`find pba_`). Client: `pba_cl_enable`,
`pba_debug 1` (draws portals and paths). Menu: Spawn menu > Utilities > Physically Based Audio.

## Optional native backend (Steam Audio)

`native/` builds `gmcl_pba_win64.dll`, an optional binary module using Valve's Steam Audio.
It cannot be shipped through the Workshop: download it with `phonon.dll` (Steam Audio's runtime) from
the [latest release](https://github.com/ExtReMLapin/gmod-pba/releases/latest) and put both in
`garrysmod/lua/bin` (see [Install](#install)), or build it as below. Without it, PBA runs in pure Lua as
described above.

The module is 64-bit only: start the 64-bit game (`gmod_win64.exe`, Steam's 64-bit launch option),
not the 32-bit `gmod.exe`. A 32-bit game says so in the Steam Audio tab instead of loading the module.

The `phonon.dll` we use comes from [our Steam Audio fork](https://github.com/ExtReMLapin/steam-audio/releases/tag/v4.8.1-pba.4):
4.8.1 (current `master`) plus about forty fixes, nearly all sent upstream as pull requests
(the list is in the [release notes](https://github.com/ExtReMLapin/steam-audio/releases/tag/v4.8.1-pba.4)). `native/fetch_deps.py` downloads it
(`--official-phonon` keeps Valve's), and we will go back to the official one once Valve releases
a fixed version. The fork has no Linux build, so on Linux `libphonon.so` is still the official 4.8.1.

With the module installed:

- the world (brushes and terrain displacements) is loaded into a Steam Audio scene; occlusion of
  the direct line becomes volumetric, so transitions around door frames are smooth;
- `pba_native_render 1` (experimental): processed sounds are played by the module itself,
  with a real 3-band EQ, air absorption, weapon directivity and HRTF binaural rendering
  (headphones) or stereo panning (speakers, `pba_native_out 1`), loops included;
- room reverb (`pba_native_reverb`) and **echoes of loud sounds** (`pba_native_echo`):
  Steam Audio reflections simulated on a background thread, for the room around the listener
  and for each gunshot / explosion position (convolution + parametric tail, first-order
  ambisonics decoded to HRTF). Echoes also apply to sounds the engine plays directly: the
  server relays loud sounds only to clients that render echoes;
- `pba_native_paths 1` (experimental): Steam Audio's baked pathing replaces the probe graph,
  rendered as a sound field (several arrival directions), bake kept on disk;
- doors are moving objects of the Steam Audio scene (`pba_native_doors`): reflections,
  echoes and baked paths see them closed or open;
- custom HRTF: a SOFA file in `data/pba/hrtf/`, named by `pba_native_hrtf`.

- `pba_native_all 1` (default with native rendering): every sound, also in clear sight, is
  played by the module (HRTF, reverb); the server relays them to that client only
  (`pba_native_relay`, admin).

- radios and music players of other addons (`sound.PlayURL` / `PlayFile` 3D channels) are
  heard through openings and attenuated by walls (transparent detour, `pba_streams`);
  with the module they are also really muffled (`pba_streams_filter`, BASS DSP EQ).

Settings: **context menu (C) > PBA Sound** (a window with the Player, Steam Audio and Server
tabs), the console command `pba_menu`, or Spawn menu (Q) > Utilities > Physically Based Audio. Steam
Audio options are greyed out when the module is not installed or the server forbids it.
Server admins can forbid the native backend with `pba_allow_native 0`. Long sounds (music,
speeches, beyond `pba_max_duration`) are followed like loops (`pba_long_sounds`).
`pba_delay 1` (pure Lua, any renderer) delays processed sounds by the speed of sound.

Build (Windows x64):

1. `python native/fetch_deps.py` downloads the Steam Audio 4.8.1 SDK, Facepunch's
   gmod-module-base, miniaudio and stb_vorbis into `native/deps/`, then replaces the SDK's
   Windows `phonon.dll` with the fork's build above (SHA-256 checked; `--official-phonon` keeps
   Valve's).
2. `native\build.bat` (Visual Studio 2022 or later C++ tools, CMake, Ninja; set `VCVARS` to your
   `vcvars64.bat` if Visual Studio is not in the default place) builds
   `native/build/gmcl_pba_win64.dll`.
3. Copy `gmcl_pba_win64.dll` and `native/deps/steamaudio/lib/windows-x64/phonon.dll` into
   `garrysmod/lua/bin/`, with the game closed (a loaded `phonon.dll` is never released).

The Workshop updates the Lua, not the module. With the module installed (and only then), the
client asks GitHub's public API (`api.github.com`, nothing else, at most once a day) for the
latest release and says in the console and the Steam Audio tab when a newer one is out.
`pba_update_check 0` turns this off.

The native module (`native/`) is MIT licensed (see `native/LICENSE`).

## Demo map

`maps/pba_demo.bsp` ships with the addon: `map pba_demo`. It is a walk through small test rooms
(a neighbour behind a wall, a nightclub, a window, a shooting range, a garage door, a pool,
a passing train, another addon's radio, wall materials, a long detour...). At each room's desk,
buttons switch between **A** (original game), **B** (PBA Light) and **C** (PBA + Steam Audio, when
the module is installed) and play the room's sounds; a card says what to listen for (F1 folds it).
Modes live in memory: the map never changes your settings. Text is in English, or in French when
the game language is French. On a public server, `pba_demo_admin_only 1` keeps the buttons for
admins.

## Metal pipe hall

`maps/pba_pipe.bsp` ships with the addon: `map pba_pipe`. A single big sealed hangar (68 x 34 x 17 m,
steel walls, hard roof and floor) made for the metal pipe prop (spawn menu > PBA > "Metal pipe
stack (4)"): press E on the striped button next to the spawn to drop four pipes on the pad, or spawn
the stack yourself anywhere. Steam Audio's reverb of the hall (long, with a short low end) is what
makes the clangs ring.

## How it compares

**PBA Light** is the Lua addon alone (Workshop). **PBA full** adds the optional native Steam Audio
module (Windows x64, manual install, see above). The other columns are the GMod addons that touch
the same problem, read from their code (subscriber counts noted on 2026-11-07). No other
Steam Audio integration for GMod was found, on the Workshop or elsewhere.

| | PBA Light | PBA full | MilSim Weapon Acoustics | Dynamic Weapon Reverb (149 k) | Sound Muffling Effect (41 k) | Echo/Reverb Everywhere (45 k) | MP Distant Sounds Fix (12 k) | 3D Stream Radio (387 k) |
|---|---|---|---|---|---|---|---|---|
| Sounds handled | all | all, plus other addons' radios | gunfire, explosions | gunfire | all | none in particular (global reverb) | loud distant sounds | its own radio |
| Sound comes **from the door or window** | ✅ | ✅ | — (straight line) | — | — | — | — | — |
| Several paths (two doors, two directions) | ✅ | ✅ | — | — | — | — | — | — |
| Walls: loss by material and thickness | ✅ | ✅ | ◐ 0 / 0.5 / 1 occlusion | ◐ occlusion rays | ◐ estimated thickness, 3 presets | — | — | ◐ volume only |
| Doors and windows, live state | ✅ | ✅ | — | — | — | — | — | — |
| Half-open doors: real gap, Fresnel zone | ✅ | ✅ | — | — | — | — | — | — |
| Open door lets the room's reverberant sound out | ✅ | ✅ | — | — | — | — | — | — |
| Props shadow and diffract, also in front of a doorway | ✅ | ✅ | — | — | — | — | — | — |
| Water surface between source and listener muffles | ✅ | ✅ also in the reverb scene | ? | ? | ? | — | — | — |
| Loops and long sounds (music, engines), server and client side | ✅ | ✅ | — | — | ◐ | — | — | its radio |
| Other addons' 3D radios (BASS) muffled | ◐ level and position | ✅ really filtered, or fully rendered | — | — | — | — | — | ◐ its own, volume |
| Room reverb | engine | ✅ simulated on the map's geometry and materials¹ | ◐ recorded tails | ◐ recorded tails | — | ◐ one global DSP preset | — | — |
| Gunfire echoes | — | ✅ simulated | ◐ recorded tails | ◐ recorded tails | — | — | — | — |
| Speed-of-sound delay | ✅ (real path) | ✅ | ✅ | ✅ | — | — | — | — |
| HRTF (3D over headphones) | — | ✅ | — | — | — | — | — | — |
| Doppler | — | ✅ | — | — | — | — | — | ◐ BASS |
| Supersonic crack, per-weapon layers | — | — | ✅ | ✅ | — | — | — | — |
| Distant battle volume floor | ◐ obstructed players, up to 6 000 u | ◐ same | ✅ | ◐ | — | — | ✅ | — |
| Exactly vanilla when off | ✅ | ✅ | ? | ? | ? | — | — | ✅ |
| Network | targeted relay, ~25 bytes | same, plus opt-in relays | ~20 bytes per shot | shot relay | `WriteTable` to the PAS | none | 1 message per player per sound | — |
| Every feature switchable (server / client) | ✅ | ✅ | ◐ | ◐ | ◐ | ◐ | — | ◐ |

¹ Measured limit: with the current 0.5 s simulation window, Steam Audio's reverb time estimate
saturates around 1.2 s, so hard materials (tile, concrete, metal) sound alike; absorbent ones (foam)
are clearly drier.

**Where the others do better.** MilSim Weapon Acoustics and Dynamic Weapon Reverb play tails
recorded by sound designers: an instant "movie" gunfire feel that PBA does not try to give
(the full version simulates echoes instead, more correct, less produced). Light's muffling uses the
engine's two low-pass presets, in steps. PBA costs about 0.14 ms of Lua per processed sound.
They are complementary: weapon-layer addons can run on top of PBA. Sound Muffling Effect does the
same job as PBA and is switched off automatically (`pba_compat_auto`).

## Known limits

- Sounds with a scheduled start time are left vanilla. Sentences (Combine radio chatter, NPC lines
  from `sentences.txt`) are relayed and muffled (`pba_sentences`); with the module they are assembled
  and played by it (`pba_native_sentences`). Without it, the muffled copy has no lip sync and is not
  followed while it plays.
- 2D sounds (`surface.PlaySound`, UI) are not spatial and are not touched.
- Short sounds are followed while they play only up to `pba_oneshot_follow_max` at once; beyond that
  a copy stays where it started.
- Sounds from other addons sent with an explicit recipient filter are left alone.
- Voice chat is not processed.
- Maps whose BSP lumps are compressed (rare in GMod) fall back to wall muffling only.
- Probe graphs are capped at 30 000 probes; very large maps are covered from the spawn points out.
- Light has no reverberation of its own: room acoustics are left to the engine's DSP (the native
  module simulates it).
- The native module renders in stereo (binaural headphones or two-speaker panning), whatever
  `snd_surround_speakers` says: on a 5.1 / 7.1 setup its sounds are plain stereo (what the system
  mixer does with them is up to it), the engine's own sounds keep their surround.
- The native module simulates the room it measures. The room type a soundscape asks for
  (`dsp` / `dsp_volume` in `soundscapes_*.txt`) is not applied to the sounds it renders, and a
  soundscape's own loops (`playlooping`) stay with the engine.

## Compatibility

- **Sound Muffling Effect** does the same job and is turned off automatically
  (`pba_compat_auto 0` to keep both).
- **Dynamic Weapon Reverb**: its reverb is fine; its occlusion rays overlap (`cl_dwr_occlusion_rays 0`).
- **Echo/Reverb Everywhere**: complementary.

## Development

- `lua/autorun/pba_init.lua` loads the files of `lua/pba/` in order; every tunable is a convar
  declared in `lua/pba/sh_config.lua`.
- `test/` holds the test suite. Most tests drive a running game through the
  [gmod-mcp](https://github.com/ExtReMLapin/gmod-mcp) server (`test/mcp.py`, its small
  command-line client, reads the server address from Claude Code's `~/.claude.json` or the file
  named by `CLAUDE_JSON`); `python -u test/run_battery.py test/mcp.py --smoke` runs the core checks (under 2 minutes),
  `--quick` the checks to run before a merge, no option the full battery (long, needs ffmpeg; split it
  across several games with `--only=` and the `MCP_INSTANCE` variable). The pure unit suite also
  runs without the game: `pip install lupa`, then `python test/offline/run_pure.py`.
- `maps/src/gen_maps.py`, `gen_demo.py` and `gen_pipe.py` generate the test maps, the demo map and the pipe hall;
  `sh maps/src/build_maps.sh [maps]` compiles them with the game's vbsp / vvis / vrad
  (`GM=<GarrysMod folder>` if the game is elsewhere). `gen_demo.py` also writes
  `lua/pba/demo/sh_rooms_gen.lua`, the only source of the demo's positions. `gen_pipe.py` likewise writes
  `lua/pba/demo/sh_pipe_gen.lua`.
- `pba_demo <scenario>` (repository only, not in the Workshop package) places the listener and a
  repeating source on a test map: the bench behind `test/run_scenarios.py`.
- `python tools/make_release.py` builds the release zip (see the script's help).
- Publishing a GitHub release runs `.github/workflows/release.yml`: the zip is attached to the release
  and, once the Workshop item exists, the addon is uploaded to the Workshop (setup in the workflow's header).

Licence: GPL-3.0-or-later, except `native/` (MIT). See `THIRD_PARTY.md` for attributions.
