# Changelog

All notable changes to this project will be documented in this file.

## [1.7.2] - 2026-12-09

### Changed
- Picks up game-common 1.26.0: countdowns and timers measure fractions of a
  second (a round ends on time), and in the board zoom several short drags
  add up.

## [1.7.1] - 2026-12-09

### Changed
- Picks up game-common 1.25.0: thick lines from the Display setting reach
  more boards, the board zoom keeps clue bands on every side, and board
  refreshes go through the screen.

## [1.7.0] - 2026-12-09

### Added
- Records (menu → Records): puzzles solved per size and level, and the streak
  of days with a puzzle solved. A puzzle solved with a hint or with the
  solution shown does not count. A Daily Challenge solved is reported to the
  Dashboard, which marks it done on the solve rather than on launch.

### Changed
- Picks up game-common 1.24.0: the shared Display setting (larger text,
  thicker grid lines, landscape controls on the left), Records and Daily
  Challenge solves, board zoom where cells are small.


## [1.6.8] - 2026-12-09

### Changed
- Picks up game-common 1.23.0: timers and play time stop while the reader
  sleeps, and a saved game that can no longer be read offers to start a new
  one instead of keeping the game from opening.

## [1.6.7] - 2026-12-09

### Changed
- Picks up game-common 1.22.1: the category table knows the games released
  on 2026-11-30. No change to this game.

## [1.6.6] - 2026-11-30

### Changed
- Picks up game-common 1.22.0: grid topology and hexagon drawing for the new
  board variants, and the Daily Challenge's board of the day. No change to
  this game.

## [1.6.5] - 2026-11-24

### Changed
- Picks up game-common 1.20.0: a deferred action no longer runs once the
  game is closed or a new game has started, and the game is saved a few
  seconds after a move instead of after every one, and at once on close,
  suspend or power-off.

## [1.6.4] - 2026-11-24

### Changed
- Picks up game-common 1.19.0: with the Dashboard installed, the title bar's
  close icon becomes a house that goes back to it.

## [1.6.3] - 2026-11-24

### Changed
- Picks up game-common 1.18.0: a status line cut off with "…" opens in full
  when tapped, so a long hint can be read.

## [1.6.2] - 2026-11-18

### Changed
- Picks up game-common 1.17.0 (a board redraw fix used by chess, binairo and
  tatami; no change in this game).

## [1.6.1] - 2026-11-12

### Changed
- Picks up game-common 1.16.0: games for two readers (new Two readers
  category) and the shared Start / Join dialog.

## [1.6.0] - 2026-11-05

### Changed
- The three levels are now really different. Before, every level raised
  the number of black cells until the puzzle had one solution, so Easy,
  Medium and Hard all looked the same, and up to 40% of puzzles could not
  be finished by logic alone. Each puzzle is now graded by a solver that
  reasons like a person and never guesses:
  - Easy: the basic rules are enough (a lone number stays white, X Y X,
    A A side by side, a black cell's neighbours, a white cell's twins);
  - Medium: you also need to keep the white cells connected once or twice;
  - Hard: connectivity is needed again and again (3+ times on 5×5,
    4+ on 7×7).
  No puzzle at any level needs trial and error.
- The puzzle is checked against the rules when the grid is full, so any
  shading that keeps them counts as solved.
- Puzzles are new for the same seed, so the Daily Challenge changes once.

## [1.5.2] - 2026-11-04

### Fixed
- A game no longer crashes when an outdated plugin is installed alongside:
  shared modules left behind by an older plugin are replaced by this
  plugin's own copy instead of being used as they are.

## [1.5.1] - 2026-11-04

### Changed
- Uses less memory: the game loads when you open it, not when KOReader
  starts, so it no longer takes memory or startup time while unplayed.

## [1.5.0] - 2026-11-04

### Changed
- Much faster puzzle generation: 7×7 Easy took up to 2.9 s on a desktop
  (over a minute on an e-reader); it now takes a few hundredths of a
  second (under a second on a Kobo). The uniqueness check deduces forced
  cells (neighbours of a black cell, duplicates of a white one, cells
  that keep the white area connected) instead of checking each row only
  once complete. Puzzles are the same as before for the same seed, except
  the few the old check gave up on.
- A "Generating puzzle…" bar appears if generation still takes a moment
  (needs game-common 1.12.0).

## [1.4.4] - 2026-11-03

### Changed
- Picks up game-common 1.11.0: the shared on-screen keyboard (where used)
  gives every key the same letter size, and the no-repeat history helper.

## [1.4.3] - 2026-11-02

### Changed
- Picks up game-common 1.10.0: the shared Tools → Games menu also lists
  the games' new "· multiplayer" entries under Party & quiz.

## [1.4.2] - 2026-11-02

### Changed
- Listed under **Tools → Games**, grouped by category, instead of its own
  entry in the Tools menu (game-common 1.9.1).

## [1.4.1] - 2026-10-30

### Fixed
- The X that Check puts on a wrongly shaded cell is now white: it was drawn
  black on the cell's black background, so it could not be seen.

## [1.4.0] - 2026-10-30

### Added
- "Daily Challenge" in the menu, right after "New game": today's puzzle at
  your size and difficulty, the same grid for everyone playing it today.
  Needs game-common 1.7.0.

## [1.3.0] - 2026-10-30

### Added
- "New game" once the puzzle is solved: the action bar shows it in place of
  Check, Hint and Undo, so the next puzzle no longer needs the menu.

### Changed
- Redesigned play screen, in line with the other games: a full-width action
  bar, a larger board that fills the available room, and one frame around
  it. The status line reads "size · difficulty · Unknown: n" and wraps in
  landscape instead of being cut off.
- Cells marked white are circled -- a ring around the number, the usual
  Hitori notation -- instead of a small ring in the corner that sat on top
  of the digit once the number filled the cell.
- Title-bar menu in the same order as every other game, with the current
  values shown: "Size: …" (was "Grid: …"), "Difficulty: …" (was "Diff:
  …"), and "Show solution" / "Hide solution" (was "Show result" / "Hide
  result").
- New README screenshot.

### Fixed
- Tapping Undo crashed the game ("attempt to call method 'undo'").
- Using Hint wiped the saved game: the board was saved as nothing. And when
  a hint fills the last cell, the status now shows the win message.
- The board's closing grid line was drawn just past its right and bottom
  edges.

## [1.2.2] - 2026-10-07

### Fixed
- The Tools menu entry is translated again. `main.lua` took `_` from
  KOReader's `gettext`, which knows nothing of this plugin's strings, so the
  menu label stayed English while the game's own screen, which goes through
  `i18n`, was translated. `_` now comes from `i18n` here too.
- `i18n_fr.lua` shipped to the device but was never loaded: nothing called
  `i18n.extend()` on it, so the whole table was dead weight. main.lua now
  merges it in before the menu entry is built.


## [1.2.1] - 2026-10-01

### Fixed
- Picks up game-common v1.5.0. Play statistics were recorded under a key no
  tool could match: `ReaderUI`/`FileManager:registerModule()` rewrite a plugin
  instance's `name` to `reader<id>` / `filemanager<id>` right after it is
  built, so this game's sessions were split across two rows and neither
  carried its plugin id. Rows written under the old keys are merged back on
  first read. The same release brings the `stopPlugin()` /
  `deletePluginSettings()` hooks KOReader 2026.07 calls when a plugin is
  deleted from the device (PR #15240).

  No change to this plugin's own code -- it inherits all of it from the
  shared library.

## [1.2.0] - 2026-09-30

### Added
- **Hint** button. Two taps, not one: the first says which cell is about to
  give, the second acts on it -- a player who is told where to look usually
  finds the rest themselves, and only pays for the full reveal if they want
  it. A cell that contradicts the solution is always reported before a fresh
  one is revealed, and on a mistake the hint empties the cell rather than
  solving it.

## [1.1.12] - 2026-07-31

### Fixed
- `board_widget.lua` referenced Blitbuffer color constants that don't
  exist (COLOR_GRAY_C / COLOR_GRAY_A), which evaluated to `nil` and crashed the
  color-comparison in `paintTo()` as soon as the corresponding
  highlight was drawn. Now uses the correct constant name(s)
  (COLOR_GRAY / COLOR_LIGHT_GRAY).

## [1.1.8] - 2026-07-29

### Fixed
- Generated puzzles had no uniqueness verification — a candidate
  black-cell shading was accepted as soon as it was structurally valid
  (no adjacent black cells, connected white region, a valid row/column
  number assignment), with no check that it was the only shading
  consistent with the numbers shown. At the nominal per-difficulty
  density this meant puzzles were essentially never unique. Generation
  now escalates the black-cell density in bounded steps and verifies
  each candidate with a backtracking solution counter, accepting only
  a puzzle proven to have exactly one solution.
