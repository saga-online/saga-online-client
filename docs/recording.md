# Recorded play data

Saga Online game servers may record game play data from their rounds for AI research. This
page explains why we record data, what is recorded, where it is kept, and how to have your
recordings removed.

## Which servers record

A server that records play data is marked with a disk icon in the server list, and its
tooltip reads *"Server records game data"*. The first time you join such a server, the game
asks whether you agree to your play being recorded. If you click no, then no data is
recorded and you will not join the server. Servers without the icon record nothing.

Your answer is kept with your account, so you are asked once. To withdraw your recording
consent, see [Removing your recordings](#removing-your-recordings).

When you start a game server yourself with **Record play data** ticked, the same applies to
every player who joins your server (you included).

## Why we record

We study how AI agents can learn to play games such as Saga Online. Such agents can learn
from recordings of human play data. Hence, we record play data and will use it to train AI
agents to play the game. We may also publish the recordings as publicly available datasets,
so that other researchers can train their agents to play the game.

## What is recorded

For each round on a recording server, the game records:

- **Every player's inputs and choices**, step by step: movement, abilities cast, items used,
  bought and sold, abilities learned and placed, skill points spent, team and spawn point
  changes. This covers every player in the round.
- **The state of the game** to replay the round exactly: positions, health,
  the abilities in flight, and so on.
- **When each step happened on each player's computer**, so that the effect of network
  delay can be studied. In published datasets, these times count from the player's start of
  the round, with no date or time of day.
- **The round's facts**: the map, the mode, the round's number, the game's version and the
  server's name.
- **Each player's account name and account number**, which tie a player's inputs together
  within the round.

The following are **not** recorded: IP addresses, chat messages, and anything from
your computer other than the game's own inputs.

Before a recording is published as part of a dataset, every account name is replaced with a
pseudonym (`player-0001`, `player-0002`, ...), and no account number is published. The table
linking pseudonyms to account names is not published.

## Where recordings are stored

Each player's game client sends its recording to the game's root server while the round
is played. The root server currently runs on a machine in Germany.

## Removing your recordings

You can withdraw your recording consent and have your recordings removed at any time, on
your [account page](https://saga-online.app/account/). When you withdraw your recorded play
there:

- every recorded round you played in is deleted from the server, for all players in it,
  since each round is one recording of everyone in it;
- your agreement is withdrawn, so the game asks you again before you next join a recording
  server.

The account page also lets you take back your agreement alone. That stops future recordings
and keeps what was recorded already.

Removal applies to every dataset published after your request. A dataset that was already
published cannot be recalled.
