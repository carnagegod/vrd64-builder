# Virtua Racing Deluxe 64

**A native Nintendo 64 fan port of SEGA's Virtua Racing Deluxe for the Sega 32X.**

Virtua Racing Deluxe 64 is an independent Nintendo 64 port written in C using libdragon and tiny3d. It runs natively
on the Nintendo 64 and does not emulate the Sega 32X.

Courses, vehicles, menus, music and sound effects are converted at build time from the original game data. The game
logic is reconstructed from the original program.

The original soundtrack is generated from your ROM using the original sound driver's data. No external music
recordings are required.

This is an unofficial fan project and is not affiliated with, endorsed by or connected to SEGA or Nintendo.

## Download and build

The VRD64 Builder generates the Nintendo 64 cartridge image locally on your computer. The current version is
**VRD64 Builder 1.0.0**.

**[Download the VRD64 Builder from GitHub Releases](https://github.com/carnagegod/vrd64-builder/releases)**

### Requirements

- Windows 10 or Windows 11 (64-bit).
- 8 GB RAM recommended.
- Approximately 450 MB for the extracted Builder.
- At least 1 GB of additional free disk space at the output location while the build runs.
- The Microsoft Visual C++ v14 Redistributable (x64), version 14.51.36247.0 or newer, installed from Microsoft:
  [https://aka.ms/vc14/vc_redist.x64.exe](https://aka.ms/vc14/vc_redist.x64.exe). Many computers already have it.
  The Builder checks for it before it starts. If it is missing or too old, a message shows the required and the
  installed version with two buttons: **Download from Microsoft** opens this link in your web browser, **Exit**
  closes the message. The Builder never downloads or installs anything itself: run the downloaded installer, then
  start the Builder again.
- Your own legally obtained copy of Virtua Racing Deluxe (USA) for the Sega 32X.
- A Nintendo 64 with an Expansion Pak, or compatible hardware with 8 MiB of memory.

The original ROM must be the USA release, with a file size of 3,145,728 bytes and the SHA-256
`cc2917895842ba42ce871a07a327c5467a5b5df8b7999ccc4b7b5bea9d4caf6b`. The Builder verifies its size and SHA-256
before it builds anything; the ROM is only read, never changed.

### How to build

1. Download `VRD64Builder.zip` from the Releases page and compare its SHA-256 with [SHA256SUMS.txt](SHA256SUMS.txt)
   (for example with `certutil -hashfile VRD64Builder.zip SHA256`).
2. Extract the complete ZIP archive to a local folder. Do not change any file inside it: the Builder verifies every
   file before each build.
3. Start `VRD64Builder.exe`.
4. Select your original Sega 32X ROM.
5. Choose an output location, start the build and follow the instructions in the application.
6. Once completed, copy the generated `vr64.z64` cartridge image to your flashcart or open it in a supported emulator.

The Builder includes the required build tools. No separate compiler, Docker installation or development environment
is required, and the build needs no network connection or administrator rights. Only installing the Microsoft Visual
C++ Redistributable, if it is not already present, needs administrator rights once. The Builder package contains no
Microsoft runtime files; it uses the ones the Redistributable installs in Windows.

Build times depend on your computer. A build typically takes approximately 8–30 minutes.

The expected SHA-256 of the generated Nintendo 64 ROM is:

`eda3662aa549ecb7236f93ec8d3913fad1ff3db09c89adab5e45700f6de639f3`

The Builder checks this value itself before it reports a completed build. A command-line build is also available
(`build.cmd`); the `README.txt` inside the package describes it.

The additional corresponding-source archive (`VRD64Builder-sources.zip`) is provided for third-party licence
compliance. It is not required to build or play the game.

No original Sega 32X ROM, extracted commercial game assets or finished Nintendo 64 cartridge image is provided.

## Features

### Original game

- All five courses: Big Forest, Bay Bridge, Acropolis, Highland and Sand Park.
- All three vehicle classes: FORMULA, STOCK and PROTOTYPE.
- Automatic and manual transmission.
- Arcade Mode with EASY, NORMAL and HARD difficulty levels.
- Time Attack over 5, 10, 15 or 20 laps, including split times.
- Two-player split-screen VS Mode with individual transmission and handicap settings.
- Computer opponents, race positions, vehicle damage, collisions and manual gear shifting.
- Pit stops on Big Forest, Acropolis and Highland.
- Four racing cameras, from cockpit to far chase view.
- Replay after Arcade races, with the original camera sets and a manual overhead view.
- Original unlockable Mirror Mode.
- Original presentation, including the SEGA logos, attract demo, title screen, menus, results, Name Entry, RECORDS,
  Ending and credits.
- Original music, speech and sound effects.
- Original Sound Test with B.G.M., S.E. and VOICE categories.
- Six control layouts (TYPE A–F), adapted to the Nintendo 64 controller, and an EDIT option for individual button
  assignments.

### Nintendo 64 additions

- Native analog-stick and D-Pad steering with adjustable analog deadzone.
- Three-player and four-player split-screen multiplayer.
- Unlockable Reverse Mode for all five courses: a new mode driven in the opposite direction, not a mirror image.
- Mirror and Reverse courses in Time Attack and VS once they are unlocked.
- Increased draw distance compared with the original 32X version.
- Real transparency for vehicle shadows and tyre smoke, replacing the original checkerboard effect (no vehicle
  shadows in three- and four-player races, no tyre smoke in four-player races).
- Configurable output filtering through the SHARPNESS setting.
- Fixed frame-rate caps with presets, set separately for 1P, 2P, 3P, 4P and Replay.
- Separate MUSIC and SOUND volume settings.
- Independent tyre-squeal and passing-sound channels.
- Rumble Pak support.
- Controller Pak support for game progress, records and system settings.
- Separate records for NORMAL, MIRROR and REVERSE.
- Configurable three-letter PLAYER ID.
- Rotating, static or disabled course map.
- Optional single-player Debug Overlay showing the measured frame rate and position.
- Arcade TIMER OFF option for driving without the countdown.
- Nintendo 64-specific presentation: a "64" addition on the title screen and N64 controller artwork on the OPTIONS
  and CONTROL screens.
- Flashcart ROM metadata (title, author, date) shown by N64FlashcartMenu.

### Audio improvements

Every music cue is generated as a complete stereo file, combining the original FM music and DAC percussion at the
original sound driver's balance.

Tyre squeal and passing sounds use independent channels instead of interrupting other effects through the original
shared effect channel.

The original soundtrack, speech, effect priorities and playback timing are preserved.

The FASTEST LAP cue includes the original spoken announcement and crowd cheer and plays at the MUSIC volume.

## Hardware requirements

A Nintendo 64 with 8 MiB of memory is required.

An original Nintendo 64 must have an Expansion Pak installed. On a console with only 4 MiB, the game stops at startup
and displays:

**VR64: 8 MiB EXPANSION PAK REQUIRED**

A 4 MiB version is not planned.

Original Nintendo 64 hardware is the primary development and performance target. The game has been optimized and
tested on an original Nintendo 64 running the game from a SummerCart64 flashcart.

An original Nintendo 64 does not require overclocking when using the Original N64 preset.

## Frame rates

The game supports five fixed frame-rate limits:

| Setting | Description |
|---|---|
| 20 FPS | 32X-Mode |
| 24 FPS | Movie-Style |
| 25 FPS | PAL-Style |
| 30 FPS | Default |
| 60 FPS | OC experimental |

These settings affect rendering frequency only.

The game simulation always runs at the original 20 Hz. Physics, opponents, timers, audio and Replay retain their
intended speed independently of the selected frame-rate limit.

The PAL-Style option is a frame-rate setting, not a switch to PAL video output; the game keeps 60 Hz video.

### FPS presets

| Preset | 1P | 2P | 3P | 4P | Replay |
|---|---:|---:|---:|---:|---:|
| 32X | 20 | 20 | 20 | 20 | 20 |
| Original N64 | 30 | 30 | 30 | 20 | 30 |
| OverClocked FPGA | 30 | 30 | 30 | 30 | 30 |
| MAXED OUT | 60 | 60 | 60 | 60 | 60 |

The Original N64 preset is the power-on default.

Individual frame-rate limits can be adjusted independently. If the selected values do not match an existing preset,
the preset is displayed as Custom.

The attract demo and Ending use the Replay frame-rate limit. The SEGA logos are not affected by the limits.

Frame-rate limits are fixed targets, not performance guarantees. Particularly demanding scenes may run below the
selected limit. The game never automatically switches to a lower frame-rate cap, and there is no uncapped mode.

60 FPS is experimental and intended for overclocked hardware. MAXED OUT is a fixed 60 FPS cap, not an uncapped mode.

## Compatibility

| Platform | Status |
|---|---|
| Original Nintendo 64 + Expansion Pak | Tested; primary target |
| SummerCart64 flashcart (N64FlashcartMenu) | Tested |
| ModRetro M64 | Tested (from a SummerCart64); overclocking recommended |
| ares emulator (v148) | Supported |
| Analogue 3D | Not tested |
| Other flashcarts | Not tested |
| Other N64 emulators | Not supported |

On ModRetro M64 firmware 1.26.4, testing showed more noticeable stuttering without overclocking than on original
Nintendo 64 hardware. Overclocking is therefore recommended on the M64.

ares is currently the only officially supported emulator. Other Nintendo 64 emulators have known compatibility
problems with this ROM.

All platforms require 8 MiB of memory.

## Controls

### Racing – default TYPE A

| Button | Action |
|---|---|
| Analog Stick / D-Pad Left and Right | Steer |
| A | Accelerate |
| B | Brake |
| R | Shift up |
| Z or L | Shift down |
| C-Up | Select closer camera |
| C-Down | Select farther camera |
| Start | Pause |

### Alternative control layouts

| TYPE | A | B | Z | L | R |
|---|---|---|---|---|---|
| A | Accelerate | Brake | Shift down | Shift down | Shift up |
| B | Accelerate | Brake | Shift up | Shift up | Shift down |
| C | Brake | Accelerate | Shift down | Shift down | Shift up |
| D | Brake | Accelerate | Shift up | Shift up | Shift down |
| E | Brake | Shift down | Accelerate | — | Shift up |
| F | Accelerate | Shift down | Shift up | — | Brake |

The EDIT option swaps actions between buttons, so no action is ever lost or duplicated. Steering, camera selection and
pause controls are the same in every layout.

Each player configures their own controls in the OPTIONS CONTROL screen, never during a race.

### Menus

- A or Start: confirm.
- B: return.
- D-Pad: navigate.
- L on OPTIONS: open SETTINGS (R returns to OPTIONS).
- R on OPTIONS: open SAVES (L returns to OPTIONS).
- Left / Right on SETTINGS: change a value; holding Left / Right on a percentage for more than one second changes it
  in steps of 5.
- CONTROL with three or more controllers connected: R opens the PLAYER 3 / PLAYER 4 page, L returns.
- D-Pad on RECORDS: select car and course.
- C-Up / C-Down on RECORDS: scroll.
- A on RECORDS: switch between race and Time Attack records.
- L / R on RECORDS: switch between unlocked NORMAL, MIRROR and REVERSE records.

### Pause menu

Press Start during a race to open the pause menu with RESUME, RESTART RACE and EXIT. D-Pad Up / Down select an entry
and A confirms it; Start also resumes the race.

Settings cannot be changed from the pause menu.

In single-player races, holding A + B + C-Down while paused aborts the race, as in the original.

### Replay

| Button | Action |
|---|---|
| B | Switch camera set |
| A or C-Down | Toggle manual overhead view |
| D-Pad Up / Down (hold) | Adjust overhead view distance |
| Start | Pause / resume; while paused, A selects EXIT |

Replay is available after Arcade races, including Mirror and Reverse races. As in the original game, Time Attack and
VS races do not have Replay.

### Name Entry

- D-Pad Left / Right choose a character; Up selects upper case and Down lower case.
- A enters the character, B deletes and Start finishes.
- If a PLAYER ID is set, Name Entry starts with it filled in; you can still edit it.

## Multiplayer

Two-player VS uses controllers 1 and 2. Either controller can open the pause menu.

To play with three or four players:

1. Connect three or four controllers.
2. Select the VS tab on MODE SELECT.
3. Press D-Down on controller 1 to select 3players or 4players VS.
4. Press D-Up to return to 2players VS.

The number of players equals the number of connected controllers. All players use the same vehicle class, but each
player has individual transmission, handicap and control settings.

If a controller disconnects during a three-player or four-player race, the game pauses until it is reconnected.

## Modes, unlocks and trophies

Unlocks are earned exclusively through first-place Arcade finishes with TIMER ON. Time Attack and VS races never
count, and EASY difficulty does not count.

| Unlock | Requirement |
|---|---|
| MIRROR | Finish first on all five courses on NORMAL or HARD difficulty |
| Ending and credits | Finish first on all five courses on HARD difficulty |
| REVERSE | After Mirror is unlocked, finish first on all five Mirror courses on NORMAL or HARD difficulty (any car; NORMAL and HARD can be mixed) |

- The Ending and credits play once, after the race that completes the fifth different HARD course. Press Start during
  the Ending to skip to the SEGA logos and the title screen.
- Each course can earn awards in every mode: the original medal (NORMAL), a Mirror trophy and a Reverse trophy, each
  for first place on NORMAL or HARD. Each Arcade COURSE SELECT screen shows the awards of its own mode.
- Reverse trophies unlock nothing, not even all five of them.
- Mirror and Reverse courses become available in Time Attack and VS after they are unlocked (R or L on the COURSE
  SELECT screen, shown as `R: NEXT`).
- Existing unlocks are preserved when loading a compatible Controller Pak save; a GAME note with all five Mirror
  trophies loads with REVERSE available.

The TIMER OFF option disables the Arcade countdown and time-out. Races completed with TIMER OFF never award records,
medals, trophies or unlocks. VS races never award records, trophies, medals or unlocks; Time Attack keeps only its
own NORMAL, MIRROR and REVERSE lap and split records.

## Controller Pak and records

A Controller Pak in controller 1 is used for saving game progress and settings.

| Save note | Contents | Size |
|---|---:|---:|
| VRD64 GAME | Records of all three modes, Time Attack records, medals, HARD wins, unlocks and trophies | 24 pages |
| VRD64 SYSTEM | Difficulty level, control layouts, frame-rate limits, course map, volumes, sharpness, deadzone, Rumble, Debug Overlay and PLAYER ID | 1 page |

GAME notes are loaded manually from the SAVES page.

The SYSTEM note is read automatically at startup if a valid one exists, without writing anything; it can also be
loaded manually.

Saving is always manual. A save is written to a temporary copy first, checked and only then replaces the old note. If
the Controller Pak does not have enough free pages, nothing is changed. The game never writes automatically and never
modifies notes belonging to other games.

NORMAL, MIRROR and REVERSE have separate race and Time Attack record tables. Time Attack never opens Name Entry.

The PLAYER ID setting defines the default initials for Name Entry and the name displayed beside your Time Attack lap
records. Race records keep the initials entered in Name Entry.

## Settings

The SETTINGS menu provides access to:

- FPS presets and individual frame-rate limits.
- SHARPNESS.
- Rotating, static or disabled course map.
- MUSIC and SOUND volume.
- Analog deadzone.
- Rumble.
- Controller profiles of players 1 and 2.
- PLAYER ID.
- Debug Overlay.

Rumble Pak effects include collisions, spins, off-road driving, slides, braking and the manual-transmission rev-limit
reminder.

## Experimental features and known limitations

### Steering wheel support

An experimental STEERING WHEEL profile can be selected manually in the P1 CONTROLLER and P2 CONTROLLER rows of SETTINGS
for wheels that present themselves as a Nintendo 64 controller.

The profile was designed for the Blaze VRF1 X-Cellerator. There is no automatic detection, the choice is not saved,
and the profile has not yet been verified with a working steering wheel.

### Display modes

The game runs at 320 × 240 with letterbox bars.

480i and alternative fullscreen display modes are not supported.

### Multiplayer

Three-player and four-player races award no records, trophies or unlocks and do not have Replay.

Performance depends on the selected frame-rate limit, the course and the combined rendering load of all player
viewports.

Five-lap races have been successfully completed on all five courses in two-player, three-player and four-player
split-screen modes during performance testing on original Nintendo 64 hardware.

### Known visual limitations

- Road and curve markings on banked corners (Big Forest, Highland, Sand Park) and in the Big Forest overhead Replay
  view show some flicker.
- Some Highland windows and distant track surfaces seen from the bridge flicker slightly.
- Sand Park shows a little flicker in a few places.
- Thin slivers may appear near the PROTOTYPE's rear fins in multiplayer.
- Some polygon seams on the PROTOTYPE vehicle may appear as small dark pixel artifacts.

### Reverse Mode

- Single-sided trackside signs disappear when viewed from behind.
- The wrong-way warning can briefly appear in certain tight corners.
- Pit stops are unavailable on the final lap.

## Antivirus software

The Builder runs many small local build programs (compilers, linkers, converters) from its own folder.

Some antivirus products may flag or quarantine these programs based on heuristic or reputation-based detection; the
build then stops with an error.

Always download the Builder from the official GitHub Releases page and verify its published SHA-256 checksum. The
SHA-256 of every file inside the package is listed in its `manifest` folder.

Please do not disable or weaken your antivirus protection to run the Builder. If your antivirus software reports a
detection, you can report a suspected false detection to your antivirus vendor.

Compatibility with every antivirus product cannot be guaranteed.

## Third-party software and source availability

Virtua Racing Deluxe 64 uses libdragon and tiny3d, along with several third-party tools and libraries used by the
Builder.

Applicable licence notices are included in the Builder package (`licenses` folder).

Corresponding source code and the relevant build instructions for the distributed third-party components are
available through the Releases page (`VRD64Builder-sources.zip`).

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [SOURCE_CODE.md](SOURCE_CODE.md) for further information.

The game development repository, internal development history and game source code are not part of this
distribution repository.

## Licence

The VRD64 Builder's own components are freeware under the
[VRD64 Builder Freeware License 1.0](LICENSE.md):

- free for personal, non-commercial use, including personal backup copies;
- you may link to the official download on the Releases page;
- you may publish gameplay videos, screenshots, streams and reviews, including monetized videos, as far as the
  project's own rights are concerned;
- commercial redistribution, bundling with commercial products and redistribution of modified Builder components
  need prior written permission.

The licence covers only the components for which the project owner holds the rights. It grants no rights to SEGA or
Nintendo intellectual property. Third-party software keeps its own licence, and mandatory statutory rights are not
affected.

## Disclaimer

Virtua Racing Deluxe 64 is an independent, unofficial fan project.

Virtua Racing and Virtua Racing Deluxe are trademarks of SEGA. Nintendo 64 is a trademark of Nintendo. These names are
used only to identify the original game you must own and the system the result runs on. The original game, its
program, graphics, sound and data belong to SEGA.

This project is not affiliated with, endorsed by or sponsored by SEGA, Nintendo or any other hardware manufacturer.

Users must provide their own legally obtained copy of the original game.

All third-party software remains subject to its respective licence terms.
