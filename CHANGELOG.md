# Changelog

What changed in each version of Saga Online, newest first.

## 0.3.1644 (2026-12-02)

### Added

- A tutorial, started with **Try the tutorial** on the login screen: a round of one's own on Stoneybridge
  with its monsters, and a window that explains the game a card at a time, from walking and
  fighting to abilities, items, the shop, chat, rounds and settings, each with things to try.
- A Settings window, opened from the Escape menu in a round and over the menu screens, and with
  **K** in a round, in place of the key configuration: tabs for the keys, the mouse, the audio,
  the display, what a round shows, the account and the game's version. Each choice names the key
  that changes it in a round.
- The choices of what a round shows (names, health bars, elements, marking, automatic targeting,
  the chat), smooth scaling and starting in full screen are kept between starts.
- Default keys can be restored, a saved login forgotten and automatic updates turned off in the
  Settings window.
- An input delay choice in the Settings window's Account tab, kept between starts and taken by
  each round as it is entered. A bot added to a server plays at the delay its owner had then.
- Stop server in the lobby of a server started from the Create Game Server screen, and a red
  cross before its flag in the server list, stop it after asking. Only the game that started it
  shows them.
- Each mark before a server's name in the server list has a tooltip.
- A game server sends its recent log to the game's root server when the root server asks for it.
- The root server asks a game server for its log when a player who was introduced to it could not
  reach it, unless the two networks rule that out or the server has gone silent.
- The game's log says each frame that took a quarter of a second or more, where its time went
  and the window's state then; a round's figures count them.

### Changed

- Full screen (F12) works on every screen: outside a round the menus are shown as large as the
  screen allows, with no title bar and black beside them. It stays on between the menus and
  rounds, and Start in full screen applies from the game's start.
- The map Ravenford is renamed Stoneybridge.
- A player turned away or moved out of a round because its connection loses packets is told so,
  with the share of the server's pings that went unanswered, instead of a round trip.
- A Mega Monster is hit, and picked by the pointer, anywhere on its picture.
- A scattered tree or other object stands with its trunk inside its area, and neither it nor its
  crown lies on a path.
- Nothing grows on sand: Frostmere's trees and one of Riftholm's stand elsewhere.
- A map saved, or started on a server, from the Create Game Server screen holds no scatter: each is
  written out as the objects it placed.
- The class and method names in the log of a released game read as in the source once decoded.
- On Windows, the saved login, a bot's key and the language model's key can be read by the
  player's account alone.
- The log says why full screen's key was not taken, a save of the key bindings that failed, and
  an admin or ban list that could not be read.

### Fixed

- A player who leaves a round is removed for every other player, also when the server's notice of
  it is lost on the way.
- A server created on this machine, and a bot, writes a log of its own at every start; none is
  written over.
- The update download checks every length, size and checksum it is told, and a connection that stalls is ended.
- What the Create Game Server screen says under the description stays where it was scrolled while a model writes a map.
- A player in a lobby or on a finished round's ranking answers the server's pings at once, and is no longer moved out of a round for its latency there.
- A player and a bot on its account fetching a server's new map at the same moment both get it; the second no longer fails to join.
- A bot that enters a running round right behind its player is no longer missing from that player's game for a few seconds.
- A round entry that fails after the server took the player in returns the player to the server's lobby.
- The ability bar casts what its selected slot holds: an ability put in the selected slot is cast at once, and an emptied selected slot casts nothing until a slot is chosen.
- A player moved out of a round for a slow link stays connected in the server's lobby; it was dropped 15 s later.
- On Windows, a settings, login or key file read while it is being saved is read once the save
  is done.

## 0.3.1384 (2026-11-29)

### Fixed

- A weapon's speed bonus lasts through a death.
- A player whose connection lost the end of a round still sees the end window and the ranking.
- A round stays in step when a player leaves it.
- A spell in flight is drawn where it is after a resync or a rejoin.

## 0.3.1194 (2026-11-27)

### Added

- A tooltip on the server owner's name in the lobby, and a line on the star in the player
  statistics' (R) help.

### Changed

- An update replaces the game file that was opened. A file of version 0.3.1190 or before is
  replaced only by downloading it again.

## 0.2.1182 (2026-11-26)

### Added

- Players at home can join a server another player hosts at home, with no port opened on
  the router. Players on networks such as a university's still need the host's port opened.
- A star before the name of the player who created a server, in the lobby's player list and
  the player statistics (R). The game information (L) names that player as the host.

### Changed

- Each server is reached through one network port, and a connection is made with one
  network round trip less.
- A server on another network of the same campus or company is reached at its inside address.
- A server's map comes over the server's own port.
- After five wrong passwords for an account, each further login attempt waits a while, from
  2 seconds up to 5 minutes. A saved login always gets through.
- The creator of a server made with Create is told in the lobby whether players elsewhere
  can reach it.
- The root server moved to a new address, 80.69.33.167. The game moves to it by itself at
  its next update, and a saved login is kept.
- The NTU servers are reached from NTU's network or over its VPN.
- Leaving a round goes straight back to the server's lobby, without the server list in between.
  The end menu's button reads Return to lobby.
- A lost network packet delays a join, a return to the lobby or any other request to a server
  by about half a second, where it cost up to 10 seconds.
- The cast key (E) and opening a shop end a walk or an attack started with a click.
- Playing guide: on a Mac on Wi-Fi, AirDrop, AirPlay and Handoff delay packets; how to turn
  them off while playing.

### Fixed

- The saved login was lost when one computer played on two servers, or when a login's
  answer was lost on the network.
- Joining a server could wait 5 seconds when the lobby's player list was lost on the network.

## 0.2.1133 (2026-11-24)

### Added

- Click to move and click to attack, beside the keys: a left click on the map walks
  there, holding the button down steers the walk, and a click on an enemy attacks it
  with the selected ability until it is gone. A yellow ring marks the point walked to,
  a red ring the target attacked. A movement key cancels the click.
- Search box on the server list, filtering by server name or map.
- Bounce stones on Stilthaven's north and south lanes; teleport stones on Menhirmoor,
  Mazeholt, Glimmerdeep and Highcrest.
- *Max. pl.* column on the server list; *Players* shows lobby and round counts.
- Allowed latency for servers (100 ms by default): a player whose connection is too
  slow is turned away at Join or moved back to the lobby. Set on the Create Game Server
  screen; shown in the game information window (L).
- Ping shown in red on the server list where it is above a server's allowed latency.
- Create Game Server: each mode's settings in a block of their own, with info icons
  for the modes, monster homes and mode settings.

### Changed

- Menus and the round's window are 900 pixels wide.
- Lobby player list and character box one row taller.
- Monster Attack is last in the Create Game Server mode list, and asks the map for 4
  monster homes when chosen.
- Ping in the player statistics (R) is the median round trip of the last 20 seconds.
- Playing guide: how a Mac opens the game the first time.

### Fixed

- Joining a round over a VPN or another network that only carries small packets.
- Players in a round briefly rewound when another player joined.
- A player could be dropped about 10 seconds after joining a round.
- Menu text fields no longer make the system's error sound.
- Stray pixels on the castle towers of the menu landscape.

## 0.2.1082 (2026-11-19)

### Added

- Screenshot key on every screen (Cmd+Shift+P on a Mac, Ctrl+Shift+P elsewhere),
  saving to the desktop.

## 0.2.1075 (2026-11-19)

### Fixed

- A game woken late by its computer (a busy machine, a window in the background)
  falling behind the round.
