# 🐷 Pass the Pigs Scoreboard

**A mobile-friendly digital scoreboard for Pass the Pigs (Biggen).**

A lightweight web application for tracking scores, managing players, and keeping game statistics while playing Pass the Pigs.

Designed primarily for iPhone, but compatible with modern desktop and mobile browsers.

## 🎲 Features

### Game Management

- Add, rename, and manage players.
- Select participants for each game.
- Change the playing order using drag-and-drop.
- Optionally draw a random starting player with an animated selection.
- Automatically rotate between players.
- Navigate to the previous or next player.
- Undo scoring actions.
- Start a new game while retaining player profiles.

### Score Tracking

- Standard scoring buttons: **1, 5, 10, 15, 20, 40, and 60 points**.
- **Oinker:** Reset a player's total score to zero.
- **Piggyback:** Eliminate a player from the current game.
- Automatically declare the winner when a player reaches **100 points**.
- Display a dedicated winner screen with final standings.

### 📊 Statistics & Game History

- Automatically save completed games.
- Track wins, games played, and win percentages.
- Record scoring actions throughout each game.
- Visualize score progression by round or individual throw.
- View historical game results.
- Maintain a Hall of Fame.
- Archive, restore, or permanently remove players.
- Delete individual games or reset statistics.

### 🌍 Languages

- 🇳🇱 Dutch (Biggen)
- 🇬🇧 English (Pass the Pigs)

Switch languages using the globe icon in the header.

## 📱 Mobile-Friendly Design

The interface is optimized for touchscreens and includes:

- Large scoring buttons.
- Touch-friendly drag-and-drop player ordering.
- Clear player navigation.
- Responsive layouts.
- Colors inspired by the original Biggen game box.

## 🚀 Getting Started

### Option 1: GitHub Pages

1. Upload `index.html` to your GitHub repository.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**.
4. Choose `main` and `/ (root)`.
5. Save the configuration.

Once deployed, open the published website in your browser.

### Option 2: Run Locally

Download `index.html` and open it in a modern web browser.

No installation, server, or database is required.

## 📲 Add to Your iPhone Home Screen

1. Open the published website in Safari.
2. Tap the **Share** button.
3. Select **Add to Home Screen**.
4. Name the shortcut **Pass the Pigs**.
5. Tap **Add**.

You can now launch the scoreboard directly from your iPhone home screen.

## 💾 Data Storage

All player information, scores, and game statistics are stored locally using the browser's `localStorage`.

**Important:**

- No personal information is uploaded to a server.
- Data is stored separately on each device.
- Clearing browser storage may remove saved information.
- JSON export and import are available for backups.

## 🏆 How to Play

1. Configure your players and their playing order.
2. Start the game.
3. Optionally draw a random starting player.
4. Roll the pigs and register the points.
5. Continue rolling or pass to the next player.
6. The first player to reach **100 points** wins.

Detailed scoring rules are available through the 📖 icon.

## 🛠️ Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser localStorage
- SVG-based score charts

No external frameworks, backend services, or database dependencies.

## 📋 Version

**Current version: 3.0.8**

### Recent Updates

- Added persistent player profiles and game statistics.
- Introduced game history and score progression charts.
- Added JSON backup and restore.
- Improved iPhone drag-and-drop player ordering.
- Added animated random starting player selection.
- Improved navigation and mobile usability.

## ⚠️ Disclaimer

This is an unofficial, fan-made digital scoreboard.

Pass the Pigs and Biggen are trademarks of their respective owners.

This project is not affiliated with or endorsed by the official game publishers.
