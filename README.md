# Biggen

**Current version: 3.4.13**

Biggen is a mobile-friendly web app for **Pass the Pigs**. Set up players, choose or draw a starting player, record throws, and review scores and game history. The interface supports Dutch, English, and Curaçao Papiamentu.

## Features

- Add, rename, reorder, select, archive, restore, and remove players.
- Choose or randomly draw the starting player without changing the roster order.
- Record throws, bank turn points, and handle special outcomes.
- Undo actions when correcting input.
- View score progression **per round** or **per throw**.
- Browse game history, statistics, and the Hall of Fame.
- Export and import game data as JSON.
- Select a language using SVG flags for the Netherlands, United Kingdom, and Curaçao.
- Responsive controls and custom SVG icons.

## Getting started

1. Open `index.html` in a browser, for example through GitHub Pages.
2. Set up players and select or draw the starting player.
3. Record each throw. Continue throwing or bank the accumulated turn points.
4. Open **Statistics** to review history, score charts, and the Hall of Fame.
5. Back up your data regularly under **Statistics → Management → Export**.

### Add to the iPhone Home Screen

Open the published GitHub Pages site in Safari, tap **Share → Add to Home Screen**. A custom Home Screen icon requires a published `apple-touch-icon.png` and a matching reference in the HTML `<head>`. Verify these assets in your deployed version: their inclusion is not confirmed in the available v3.4.13 source.

## Game rules

The in-app rules are organized into five chapters:

1. Game flow
2. Mixed combinations
3. Special outcomes
4. Points
5. End of the game

The first player to reach **100 points or more** wins. The app does **not** add a house rule that automatically declares the last remaining player the winner. The Dutch term **Lui varken** replaces the earlier typo **Luik varken**; the Papiamentu term is **Porko floho**.

## Data and compatibility

Game data is stored locally in the browser. Clearing site data or using another browser or device can make that data unavailable. Export a JSON backup regularly.

- Versions 3.4.12 and 3.4.13 reconstruct intermediate values **for chart display** without rewriting stored historical events.
- Historical round-number corrections were prepared separately as a **JSON backup**, not applied automatically by an app update. Export your current data before importing a corrected backup.
- Correcting round counts can change the Hall of Fame's **Fastest win** statistic without changing winners or final scores.
- Test undo scenarios and iPhone layout after publishing. A JavaScript syntax check is not a substitute for interactive browser testing.

## Changelog

This history is based on the documented development steps. Not every intermediate HTML version is available as a separate source file; descriptions for those versions are release summaries, not verified Git diffs.

### v3.4.13
- Reduced clutter in the **Per throw** chart by showing markers only for relevant score changes, plus starting and ending points.
- Removed redundant markers for players who were not throwing.
- Avoided duplicate markers when banking points does not change the displayed score.
- Left storage, results, and undo logic unchanged.

### v3.4.12
- Reconstructed intermediate scores in **Score progression → Per throw** from recorded throws and accumulated turn points.
- Handled banking, lost turn points, and winning throws without a separate bank event.
- Kept the **Per round** chart and stored game history unchanged.

### v3.4.11
- Fixed round boundaries when a player other than the first in the roster starts the game.
- Recorded `startPlayerId` for new games; a new round starts when play returns to that starting player.
- Accounted for eliminated players when advancing turns and rounds.

### v3.4.10
- Improved Papiamentu player setup labels to **Set up hungadónan** and **Agregá hungadó**.

### v3.4.9
- Renamed Dutch **Luik varken** to **Lui varken**.
- Updated the Papiamentu term to **Porko floho**.

### v3.4.8
- Replaced direct language switching with a language picker featuring SVG flags for the Netherlands, United Kingdom, and Curaçao.
- Added Papiamentu alongside Dutch and English, with persistent language selection.
- Some less common Papiamentu strings may still fall back to English.

### v3.4.7
- Clarified when a player banks points and ends a turn.
- Explicitly described immediate turn termination after Beestenbende.
- Clarified that play moves to the next active player after Zwijnenboel.
- Aligned Dutch and English rules.

### v3.4.6
- Reordered rules into Game flow, Mixed combinations, Special outcomes, Points, and End of the game.
- Removed the duplicate lazy-pig passage from Game flow.
- Moved the 100-point winning condition to End of the game.

### v3.4.5
- Replaced remaining visible emojis with SVG icons, including the starting-player draw, eliminated-player indicator, and close buttons.
- Removed unused emoji characters from translation strings.

### v3.4.4
- Brought the **Who starts?** screen into line with the player setup design.
- Standardized player rows, selected-player highlighting, and button sizing.

### v3.4.3
- Made **Set up players** more compact, with consistent columns for drag handle, selection, name, and delete action.
- Improved alignment on narrow screens.

### v3.4.2
- Improved responsive sizing and consistent height of statistics navigation buttons.
- Allowed **Game history** to wrap on narrow screens.
- Described during development; a separate source file is not available for verification.

### v3.4.1
- Refined the player management layout for mobile screens.
- Aligned archive, restore, and delete actions.
- Improved display of long player names and archived status.

### v3.4.0
- Transition to the 3.4 series with further interface and statistics refinements.
- An independently verified, version-specific change list is not available.

### v3.3.7
- Intermediate interface development version; source file is available, but no separately confirmed release notes.

### v3.3.4–v3.3.6
- No separately confirmed release notes. These numbers are not presented as verified releases.

### v3.3.3
- Baseline version for this changelog.
- Existing foundation for gameplay, players, statistics, and local data storage.

## Development and deployment

Biggen is distributed as a standalone HTML page. Publish the current app as `index.html` through GitHub Pages, and keep older versions separately if you want to compare releases. Do not commit personal JSON backups containing game history to a public repository.

## Known limitations

- iPhone layout and undo/recovery scenarios still require hands-on regression testing after releases.
- Historical turns with no recorded throw cannot always be reconstructed with certainty.
- Papiamentu translations should receive a final review by a native speaker.
