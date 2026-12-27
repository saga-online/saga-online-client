# Changelog

What changed in each version of Saga Online, newest first.

## 0.3.2713 (2026-12-27)

### Added

- The tutorial has a card to play each of Domination, Capture the Flag and Monster Attack.

### Changed

- The sound of learning an ability plays only when a player first gets an element.
- Cloudy weather has fewer and lighter clouds.
- The minimap marks a chosen capture point with a star beside its number.
- The minimap shows each team's flag larger and with a tooltip.
- Bots no longer show the sleep bubble.

### Fixed

- A trained bot no longer drops out of a Monster Attack round when a monster changes its target.

## 0.3.2684 (2026-12-22)

### Added

- Weather passes over the maps: clouds, fog, rain, thunderstorms and snow (Settings, Display).
- Rain and thunder are heard.

### Changed

- A player whose chosen capture point was lost comes back there again once the team retakes it.
- Moving water is less bright.

### Fixed

- A captured point's flag takes its team's colour in replays.
- The enlarged window is filled to its edges, with no black border left beside the picture.
- A river's bank runs on under a footbridge, with no strip of sand at its ends.

## 0.3.2626 (2026-12-20)

### Changed

- Spending a skill point plays a sound and shows the raise over the character.
- Right-clicking an ability not yet learned learns it and puts it in the next free slot.
- Learning an ability plays a sound.
- Capture the Flag flags stand in their team's oval.
- A scored flag fades out over its scorer.
- Monsters have a red health bar and purple marks.
- Players and monsters fade in with a ring when they appear.
- Clicking the mini map walks there.
- Marks of characters out of view stand at the nearest edge of the screen.
- The tutorial has a card on the map.

## 0.3.2600 (2026-12-19)

### Changed

- The server list's invitation to create a server shows until the list is full.
- A capture point's progress bar has a black border.
- Team markers are flat, half-transparent ellipses at the feet.
- Pointing at a player shows its team marker.
- Monsters show no team marker.

### Fixed

- A Mega Monster's death is drawn at its size.
- A replay plays a capture's count and its take.
- A replay shows an item used, with its picture and sound.

## 0.3.2531 (2026-12-16)

### Changed

- The login screen's panes sit a little higher.

## 0.3.2528 (2026-12-16)

### Added

- An official server for each mode, named by its mode.

### Changed

- The official servers play a new map each round, one made for their mode.

## 0.3.2513 (2026-12-16)

### Fixed

- A round window reopened quickly keeps updating.
- The resync box no longer stays hidden through a resync.

## 0.3.2505 (2026-12-15)

### Added

- The client films replays for pySaga's videos.

### Changed

- A cast goes through as soon as its ability shows ready on the bar.
- A cast refused for its target's distance or sight says why during a cooldown too.

## 0.3.2432 (2026-12-13)

### Changed

- Bots cast, buy and use items on the same tick as a player's order would.
- Each Monster Attack round spawns its monsters in an order of its own.
- Abilities that land at the same moment act together.
- A character pulled twice at once walks one straight line.
- A character thrown along a wall's edge no longer takes the crash's damage many times at once.
- A replay with a trained bot whose file has changed since is refused, naming the file.
- A replay's jump shows the fire, wind and opening bursts of the area spells running.
- A replay shows each character in the same look every time it is watched.

## 0.3.1829 (2026-12-08)

### Changed

- The login note for an account not yet confirmed links to the account page.

## 0.3.1822 (2026-12-07)

### Added

- Email updates, chosen on the account page.
- Every email update ends with a link that stops them.

### Changed

- An account plays once its email is confirmed.
- An account not confirmed within 7 days is removed.
- A new email address replaces the old one once it is confirmed.
- A deleted account's name becomes free again.

## 0.3.1814 (2026-12-07)

### Changed

- The official servers record their rounds.
- The game's file is now saga-online.jar.

## 0.3.1796 (2026-12-06)

### Added

- A bot can play a policy trained to act by clicks.
- The game has a licence, LICENSE.md, which the jar carries too.

## 0.3.1754 (2026-12-05)

### Added

- Hindi, in the game and on the website.
- Settings has a choice to show or hide the HUD.

## 0.3.1742 (2026-12-05)

### Added

- The login screen links to the account page of the game's new website, saga-online.app.

### Changed

- The tutorial's player is named Player.
- The login screen's invitation is reworded and as wide as the login form.

### Fixed

- Full screen could open on another screen than the window's.
- A Monster Attack replay shows its monsters.

## 0.3.1644 (2026-12-02)

### Added

- Tutorial, started from the login screen.
- Settings window (**K** in a round), in place of the key configuration.
- Round and display choices are kept between starts.
- Input delay choice in the Settings window.
- Stop server, for a server started from the Create Game Server screen.
- Tooltips for the marks in the server list.

### Changed

- Full screen (F12) on every screen.
- The map Ravenford is renamed Stoneybridge.
- A Mega Monster is hit anywhere on its picture.
- A player removed for a connection that loses packets is told so.
- No trees on paths or sand.

### Fixed

- A player who left a round could stay in the round for the others.
- A bot joining right behind its player could be missing for a few seconds.
- A player and its bot could fail to join a server with a new map.
- A failed round entry left the player outside the server's lobby.
- The ability bar could cast an ability no longer on it.
- A player in the lobby could be removed for its latency.
- A player moved out of a round for a slow link was dropped 15 s later.
- On Windows, a settings file read while it was being saved could fail.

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
