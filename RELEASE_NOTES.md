# DIALDOOM release notes

> Carrier Lost: a real-time multiplayer first-person shooter in ANSI for The Major BBS v10
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALDOOM\DIALDOOM.RLN.

## v0.2.2 (2026-12-26) Whole pictures

> Rows no longer break at the right edge of the screen

Fixed
- The BBS wraps words in a line that reaches column 80, also in a full
  screen picture. Rows lost their right end, which landed at the start of
  the next row. DIALDOOM now places the cursor again before a line gets
  that long.
- The BBS counts sound commands as text as well, and could put a line break
  into the picture just before a sound. That no longer happens.

Nothing else has changed. Players, scores and your settings stay as they
are.

## v0.2.1 (2026-12-25) The Dialsoft installer

> The same installer as DIALMENU, with the animated logo

- New installer and uninstaller: animated Dialsoft logo, live checks of the
  folder, a progress bar, and a last page that says what to do next.
- It finds the BBS on other drives, and notices by itself when you shut the
  BBS down.
- Updates keep what you changed in DIALDOOM.MSG. The old file is saved in
  DIALDOOM\BACKUP as well.
- Uninstall from Windows Settings > Apps. The hall of fame and player
  stats stay unless you tick the box to delete them.
- The game itself is the same as v0.2.

## v0.2 (2026-12-25) Music and sound

> The exchange has a soundtrack now

New
- ANSI music: 12 looping tunes and 7 jingles, all written for this game. The
  music follows the action: quiet while you look around, faster when a fight
  starts, and the boss has its own theme. The menu, arenas, breaks and hall
  of fame have theirs.
- 35 sound effects: every weapon and monster, doors, pickups, badges, getting
  hurt, a heartbeat when you are nearly out of health, and more.
- On SyncTERM and DialComm the effects play in stereo over the music, so you
  can hear which side something is on, and how far away. Terminals with ANSI
  music only get short effects between the notes.
- The game asks the terminal whether it can play sound and turns itself on
  only when the answer is yes.
- N switches between all sound, music only, effects only and off, in the game
  and on the menu, and is remembered. T on the menu plays a test tune.
- 7 new sysop settings: music, effects, sound for new players, music during
  the game, effect loudness, effects per second, ANSI music code.

Changed
- The menu lists three games going on instead of four, to make room for the
  sound line.

Upgrading from v0.1: Setup replaces DIALDOOM.MSG and keeps a copy of yours in
DIALDOOM\\BACKUP. Settings saved on the setup screens, scores and player stats
stay.

## v0.1 (2026-12-25) First version

> The night crew at Exchange 13 needs you

New
- A 3D view in plain ANSI: 80x42 "pixels" out of half blocks and shades, with
  textured walls, sliding doors, and pictures for everything in the room.
- Night Shift: co-op for up to 8 callers in the same live world. Lone Shift:
  the same, alone. Party Line: deathmatch, with bots in the empty seats.
- Four drawn shifts, then new ones are built forever. A boss waits on shift 4
  and on every fifth shift. Three deathmatch arenas.
- Five weapons, five kinds of monster, red and blue badge doors, coats,
  coffee, first aid kits.
- Map, score table, names over players, and talking inside the game.
- Works with keys as terminals send them: hold a key, or turn on Cruise and
  one press keeps you walking. FAST view for slow links.
- Sends only what changed, and never more than a caller's line can take.
- 43 sysop settings on two setup screens. Changes work at once, even in games
  that are going on.
- Hall of fame for each mode, player stats, daily game limit.

Not tried on a live board yet: please test it on a test system first.
