# Biggen / Pass the Pigs

A mobile-friendly, standalone scorekeeping web app for **Biggen (Pass the Pigs)**. Keep track of turns, scores, winners, game history and player statistics without installing an app or creating an account.

**Current version: 3.4.10**

## Features

- **Player setup:** add, rename, select and reorder players; optionally draw a random starting player.
- **Scorekeeping:** record throws and special outcomes, track turn and total scores, and move between players.
- **Special outcomes:** Lui varken (Pig Out) loses the current turn's points; Beestenbende (Oinker) resets the player's total score; Zwijnenboel (Piggyback) eliminates the player.
- **Winning:** the first active player to reach **100 points or more** wins. Being the last remaining player does not automatically award a win.
- **Undo:** reverse the last action, including after a win.
- **Statistics:** Hall of Fame, wins, win percentages, fastest wins, special-throw counts and game history with score-progression charts.
- **Player management:** archive, restore and permanently remove players; manage saved game data.
- **Import/export:** back up and restore data using JSON files.
- **Languages:** Nederlands, English and Papiamentu, selectable from a menu with SVG flags of the Netherlands, United Kingdom and Curaçao.
- **Visual design:** custom SVG pig and interface icons, responsive controls and a winner confetti animation (respecting reduced-motion preferences).

## How to use

1. Open the app in a modern browser, preferably on a phone.
2. Add or select players, arrange their order and choose **Start spel / Start game**.
3. Optionally draw a starting player, or continue without drawing.
4. Record each throw, end the turn when appropriate, and continue until someone reaches 100 points.
5. Open **Statistieken / Statistics** to view results, history and data-management options.
6. Use the language button to choose Dutch, English or Papiamentu.

For the detailed scoring table and special outcomes, open **Spelregels / Rules** inside the app. The app follows the classic Pass the Pigs rules, without the optional Hog Call variant.

## Run and publish

The app is a **single HTML file** containing its CSS, JavaScript and SVG assets. No build step, framework or server-side component is required.

To publish with GitHub Pages:

1. Place the latest app HTML in your repository as `index.html`.
2. Commit the change to your chosen branch.
3. Enable **Settings → Pages** for that branch and its root folder (if not already enabled).
4. Open the published GitHub Pages URL on your phone.

There is no separate GitHub Releases process required: versions are tracked through commits and the version label shown in the app.

## Data and backups

Game data is stored **locally in the browser** using `localStorage` (key: `biggen-v3-data`, schema version 3). It is not synchronized between devices or browsers.

- Publishing a new HTML version at the **same origin** normally retains the existing local data.
- A different domain, browser, device, or cleared browser storage may not have that history.
- Before major updates, export a JSON backup from **Statistics → Manage**.
- Importing a backup **replaces** the current stored data. Keep a copy before importing.
- Archiving a player makes them inactive without deleting historical results. Permanent removal is a separate action.

## Changes since v3.3.3

- Refined the player setup, starting-player draw, player management, statistics tabs and Hall of Fame layouts for smaller screens.
- Standardized the pig SVG sizes across scoring, statistics and rules.
- Added consistent SVG artwork for rules, charts, language, delete, import/export, trophies, dice and close controls, replacing remaining emoji icons.
- Added a winner celebration animation.
- Reorganized and clarified the game rules, including the turn flow and special outcomes.
- Renamed **Luik varken** to **Lui varken**.
- Added a three-language selection menu and Curaçao-style **Papiamentu** translations, including **Porko floho** for Lui varken.
- Updated Papiamentu player setup labels to **Set up hungadónan** and **Agregá hungadó**.
- Preserved the existing local-storage key and data schema for compatibility with saved history.

## Notes

- The app's JavaScript has passed a syntax check. Complete iPhone/browser regression testing has not yet been performed.
- Papiamentu text should be reviewed by a fluent speaker; a few less-common interface strings may still use English fallbacks.
- This is an independent scorekeeping companion, not an official Pass the Pigs product.
