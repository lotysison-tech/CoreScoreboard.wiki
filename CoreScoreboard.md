# CoreScoreboard 1.0.1

**CoreScoreboard** is a lightweight and easy-to-use scoreboard plugin for Minecraft servers running Paper or Purpur and Bukkit 1.21.x.

### Features

* Clean sidebar scoreboard
* Display player and economy information
* Easy configuration
* Fast and lightweight
* Low resource usage
* Compatible with Paper, Purpur, Bukkit.
* Supports Minecraft 1.21.x

### What's Changed in 1.0.1

* Added support for **Minecraft 1.21.1 and newer 1.21.x versions**
* Improved compatibility with **Paper and Purpur**
* Improved scoreboard stability
* Optimized plugin performance
* Reduced resource usage
* Fixed minor bugs from version 1.0.0
* Improved configuration handling

### Installation

1. Download `CoreScoreboard-1.0.1.jar`.
2. Place it in your server's `plugins` folder.
3. Restart the server.
4. Configure the plugin using its configuration file.

### Compatibility

**Minecraft Java Edition 1.21.x**
**Paper / Purpur 1.21.x**

# CoreScoreboard 1.0.0

CoreScoreboard is a lightweight and customizable scoreboard plugin for Minecraft 1.21.1 servers running Paper or Purpur and Bukkit.

## Features

- Customizable scoreboards
- Multiple scoreboard modes: NORMAL, LOCAL and PLAYER
- World-specific scoreboards
- Player-specific scoreboards
- Scoreboard priorities
- Automatic or fixed scoreboard size
- Animated scoreboard colors
- Built-in placeholders
- Player statistics
- Persistent player data
- Configuration reload
- Leaderboard management

## Commands

`/csb on` — Enable the scoreboard.

`/csb off` — Disable the scoreboard.

`/csb toggle` — Toggle the scoreboard.

`/csb reload` — Reload the plugin configuration.

`/csb status` — Show the current plugin status.

`/csb leaderboard list` — List loaded leaderboards.

`/csb leaderboard edit <name>` — Edit a leaderboard.

`/csb leaderboard delete <name>` — Delete a leaderboard.

`/corescoreboard` — Alias for `/csb`.

## Placeholders

`%player%` — Player name.

`%online%` — Number of online players.

`%world%` — Current world.

`%ping%` — Player ping.

`%health%` — Player health.

`%level%` — Minecraft experience level.

`%xp%` — Player experience.

`%kills%` — Recorded kills.

`%deaths%` — Recorded deaths.

`%time%` — Current Minecraft world time.

## Scoreboard Modes

### NORMAL

The standard scoreboard mode. The scoreboard is displayed normally to players who meet the configured conditions.

### LOCAL

Allows scoreboards to be restricted to specific worlds.

### PLAYER

Allows a scoreboard to be assigned to a specific player.

## World Restrictions

Different scoreboards can be configured for different worlds.

This is useful for servers with:

- Survival worlds
- Lobby worlds
- PvP worlds
- Minigame worlds
- Event worlds

## Priority

Each leaderboard can have a priority.

Higher-priority scoreboards can take precedence when multiple scoreboards apply to the same player.

The default priority is `0`.

## Scoreboard Size

Scoreboard size can be automatic or fixed.

Automatic sizing determines the required number of lines.

Fixed sizes can be configured from 1 to 15 lines.

## Animated Colors

CoreScoreboard 1.0.0 supports animated scoreboard colors.

Multiple Minecraft colors can be configured and the plugin cycles through them automatically.

Animation can be enabled or disabled in the configuration.

## Player Statistics

CoreScoreboard tracks player statistics that can be displayed using placeholders.

Currently supported statistics include:

- Kills
- Deaths

Player data is stored persistently.

## Permissions

`corescoreboard.use` — Allows use of CoreScoreboard commands.

`corescoreboard.admin` — Administrative access.

`corescoreboard.reload` — Allows `/csb reload`.

`corescoreboard.status` — Allows `/csb status`.

`corescoreboard.permissions` — Allows CoreScoreboard permission management.

## Installation

1. Download `CoreScoreboard-1.0.0.jar`.
2. Put the file into your server's `plugins` folder.
3. Start or restart the server.
4. Configure the plugin.
5. Use `/csb reload` after changing the configuration.

## Compatibility

**CoreScoreboard version:** 1.0.0

**Minecraft:** 1.21.1

**Server software:** Paper / Purpur / Bukkit

**Java:** 21

## Example

```text
&b&lMy Server
&7----------------
&fPlayer: %player%
&fOnline: %online%
&fWorld: %world%
&fHealth: %health%
&fLevel: %level%
&fKills: %kills%
&fDeaths: %deaths%
&7----------------