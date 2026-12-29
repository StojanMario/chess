# Game Review

A free chess website that explains why you won or lost, turns your own mistakes into puzzles, and teaches you openings move by move. Stockfish runs in your browser, so you need no account and nothing to install.

**[Open Game Review](https://stojanmario.github.io/chess/)**

![A reviewed game: the board, the coach's comment, the evaluation graph and the report](docs/review.png)

## Contents

- [Your first review](#your-first-review)
- [What the move labels mean](#what-the-move-labels-mean)
- [Practise your mistakes](#practise-your-mistakes)
- [Learn openings](#learn-openings)
- [More tools](#more-tools)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Your data](#your-data)
- [Problems and fixes](#problems-and-fixes)
- [Run it yourself](#run-it-yourself)

## Your first review

To look around first, press **try an example game** on the start page. It opens Paul Morphy's Opera Game from 1858.

To review your own game:

1. Press **Review your games**, type your Chess.com username and press **Show my games**.
2. Pick a month, then a game.
3. Choose an analysis depth. A higher depth is more accurate but slower; the default, *Fast (depth 18)*, is a good start.
4. Press **Analyze game**. The first analysis also downloads the engine.
5. If the site asks which side you played, answer it. Your mistakes are then saved as puzzles.

Then read the result:

| Where | What it shows |
| --- | --- |
| Coach box | Why the current move was good or bad, and what was better |
| Evaluation graph | Who was ahead at each point of the game |
| **Report** | Accuracy for both sides and the key moments |
| **Moves** | The full move list with labels |
| **Engine lines** | The engine's best continuations, and a button to download the annotated PGN |

Use **My next error** to jump between your mistakes. You can also move the pieces on the board to test your own ideas.

### Games from somewhere else

Open **More ways to add a game** to:

- open a `.pgn` file, with one or more games
- paste a game in PGN format, for example from Lichess
- set up a position by hand or from a FEN string

## What the move labels mean

Each move is judged by how much it lowers your chance of winning, in percentage points.

| Label | Meaning |
| --- | --- |
| Brilliant | A sound sacrifice that keeps your position good |
| Great | The best move, when every other move was clearly worse |
| Book | A known opening move |
| Best | The engine's first choice |
| Excellent | Loses less than 2 points |
| Good | Loses 2 to 5 points |
| Inaccuracy | Loses 5 to 10 points |
| Mistake | Loses 10 to 20 points |
| Blunder | Loses 20 points or more |
| Miss | Your opponent made a mistake and you did not take advantage of it |

## Practise your mistakes

**Right after a review:** press **Practise my error** to find the better move yourself, or **Play on from my error** to continue against the computer (easy, medium or strong).

**Later:** go to **Saved → Blunder Deck**. Every mistake, miss and blunder from your analysed games becomes a card. Find the best move, then say how it went:

- **Again**: the card stays due now
- **Good**: it comes back in 1 day
- **Easy**: it comes back in 4 days

The **Saved** tab also keeps your analysed games, patterns in your mistakes, and an explorer of the openings you play.

## Learn openings

![The openings page: a Ruy Lopez line with the reason for the current move](docs/openings.png)

There are 30 lines, each with a reason for every move:

| Opening | You play | Lines |
| --- | --- | --- |
| 1.e4 and the Ruy Lopez, with replies to the Sicilian, French, Caro-Kann and Scandinavian | White | 11 |
| Caro-Kann Defence | Black | 5 |
| Sicilian Defence | Black | 9 |
| King's Indian Defence | Black | 5 |

A good way to study:

1. Set **My level** (about 800, about 1200, or 1600+). It decides which lines you see.
2. Step through a line with **Learn the lines** and read the reason for each move.
3. Play it with **Practise from memory**. A line counts as learned once you finish it without a mistake.
4. Come back each day for your review. Moves you remember return after 1, 3, 7, 21 and then 60 days. Moves you miss return after 10 minutes.
5. Add at most 3 new lines a day, so the reviews don't pile up.

When you review a game, the site also shows the move where you left the lines you know.

## More tools

- **Find my brilliant moves** scans your whole Chess.com history for sound sacrifices. It can take a long time. You can stop it and continue later.
- **Estimated Elo** gives a rough rating for a single game. The formula has not been tested on real rating data, so don't take it too seriously.
- **Endgames:** positions with 7 pieces or fewer are looked up in the Lichess tablebase, which knows the exact result.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `←` / `→` | Previous / next move |
| `↑` / `↓` | Start / end of the game |
| `Space` | Play or pause |
| `F` | Flip the board |

Right-click and drag to draw arrows.

## Your data

- **Without an account,** your games and progress are saved only in your browser. Clearing the browser's data deletes them.
- **With an account** (email or Google), your progress is also stored online with Supabase and synced between your devices.
- The engine runs on your device. The site contacts Chess.com to load your games, and sends endgame positions to Lichess for the tablebase lookup.

## Problems and fixes

| Problem | Try this |
| --- | --- |
| "Could not download Stockfish" | Check your connection and turn off ad or script blockers for this page |
| No games appear | Check the spelling of your Chess.com username; it is not your email or display name |
| The analysis is slow | Choose *Quick (depth 13)* |
| Your games are missing on another device | Sign in to the same account on both devices, then press **Sync** |

## Run it yourself

The whole site is one file, [`index.html`](index.html), with no build step. You need Python 3 for these commands, or any other local web server.

```bash
git clone https://github.com/StojanMario/chess.git
cd chess
python3 -m http.server 8000
```

Then open <http://localhost:8000>. You still need an internet connection, because the libraries and the engine load from public CDNs. Google sign-in always returns to the live site, so it does not work on a local copy.

### Built with

- [Stockfish](https://stockfishchess.org/) through [stockfish.js](https://github.com/nmrugg/stockfish.js) (GPLv3): analysis and the computer opponent
- [chess.js](https://github.com/jhlywa/chess.js): the rules of chess
- [Chess.com Public API](https://www.chess.com/news/view/published-data-api): your games
- [Lichess tablebase](https://github.com/lichess-org/lila-tablebase): endgames
- [Supabase](https://supabase.com/): accounts and sync
