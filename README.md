# Biggen

**Current version: 3.4.14**

Biggen is a mobile-friendly, standalone HTML web app for **Pass the Pigs**, with player setup, scoring, starting-player selection, game history, charts, statistics, and local JSON backup/restore. Available languages: Dutch, English, and Curaçao Papiamentu.

## Features

- Add, rename, select, reorder, archive, restore, or remove players.
- Choose or draw the starting player without changing the roster order.
- Record scoring throws and special outcomes: Pig Out (Lui varken), Oinker (Beestenbende), and Piggyback (Zwijnenboel).
- Bank turn points, undo actions, and recognize the winner at 100 or more points.
- View score progression per round or per throw, game history, and Hall of Fame.
- Export/import local game data as JSON; select a language using SVG flags.

## Getting started

1. Publish the standalone app as `index.html`, for example through GitHub Pages.
2. Add and select players, then choose or draw a starting player.
3. Record throws; bank points with **Next**, or continue throwing.
4. Review **Statistics** and export a backup regularly under **Statistics → Manage → Export**.

### iPhone Home Screen

In Safari, open the published site and use **Share → Add to Home Screen**. A custom icon requires a deployed `apple-touch-icon.png` and the appropriate HTML reference; verify those assets separately.

## Game rules

The in-app rules cover Game flow, Mixed combinations, Special outcomes, Points, and End of the game. The first player to reach **100 points or more** wins. There is no additional automatic-win house rule for the last remaining player.

## Data and compatibility

- Data is stored locally in the browser; clearing site data can remove it. Export JSON backups regularly.
- Chart changes in v3.4.12–v3.4.13 reconstruct intermediate display scores without rewriting history.
- The v3.4.14 round fix applies to **new game progression**; it does not migrate previously recorded round numbers.
- Historical round corrections were handled separately through JSON backups. A corrected round count may affect **Fastest win**, but should not change winners or final scores.
- Keep private game backups out of public GitHub repositories.

## Development workflow: branches and pull requests

Use `main` as the stable production branch and a short-lived branch for each change.

For this release:

1. Create `fix/round-tracking-v3.4.14` from `main`.
2. On that branch, replace `index.html` with the v3.4.14 application and update `README.md`.
3. Commit both files, for example with `fix: correct round tracking and document v3.4.14`.
4. Open a pull request with **base: `main`** and **compare: `fix/round-tracking-v3.4.14`**.
5. Review the diff and test starting-player positions, eliminated players, undo, scores, and history. Do not merge until checks pass.
6. **Squash and merge** into `main`, verify the GitHub Pages deployment, then delete the branch.

Recommended future branch names: `fix/score-chart`, `feature/player-statistics`, `feature/pwa-support`.

## Changelog

### v3.4.14
- Fixed round boundaries when the selected or randomly drawn starting player is not first in the roster.
- Record `startPlayerId` for newly started games and in completed game history.
- Determine round changes relative to the original starting position, including when players are eliminated.
- Updated the visible application version to 3.4.14.
- Preserved existing scores, winners, undo data, and historical results; no automatic history migration.
- **Validation:** the previously failing non-first-starter round test passed. Full browser and regression testing is still recommended before merging.

### v3.4.13
- Reduced redundant markers in the per-throw chart; show relevant score changes and starting/ending points.
- No changes to stored results or undo logic.

### v3.4.12
- Reconstructed intermediate per-throw scores from accumulated turn points.
- Handled banking, lost turn points, and direct winning throws in the chart without rewriting history.

### v3.4.11
- Intended to fix rounds for a randomly chosen starting player and introduce `startPlayerId`.
- **Important:** the subsequently inspected v3.4.13 source still used roster-wrap round tracking; v3.4.14 corrects that implementation.

### v3.4.10
- Improved Papiamentu labels: **Set up hungadónan** and **Agregá hungadó**.

### v3.4.9
- Renamed Dutch **Luik varken** to **Lui varken**, with Papiamentu **Porko floho**.

### v3.4.8
- Added a three-language picker with Netherlands, United Kingdom, and Curaçao SVG flags.
- Added Papiamentu and persistent language selection; some strings may fall back to English.

### v3.4.7
- Clarified turn endings and special outcomes; aligned Dutch and English rules.

### v3.4.6
- Reorganized game rules into five chapters and moved the 100-point winning condition to End of the game.

### v3.4.5
- Replaced remaining visible emojis with SVG icons and removed unused emoji translations.

### v3.4.4
- Refined the **Who starts?** screen to match player setup.

### v3.4.3
- Improved player setup columns, control alignment, and narrow-screen layout.

### v3.4.2
- Improved responsive statistics buttons and wrapping of Game history. A separate source snapshot is not available for verification.

### v3.4.1
- Refined mobile player management, action buttons, long names, and archive status.

### v3.4.0
- Transition to the 3.4 series; a verified version-specific diff is unavailable.

### v3.3.7
- Intermediate development version; no separately confirmed release notes.

### v3.3.4–v3.3.6
- No separately confirmed release notes; not represented as verified releases.

### v3.3.3
- Baseline version for this changelog, with gameplay, players, statistics, and local storage.

## Known limitations and release checks

- Test drag-and-drop, language selection, charts, import/export, and undo in a real browser, particularly on iPhone.
- Historical turns without a recorded throw cannot always be reconstructed with certainty.
- Papiamentu wording should be reviewed by a native speaker.
- Before merging a release, confirm the visible footer version, successful tests, and that GitHub Pages deploys from `main`.
