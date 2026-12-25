<div align="center">

<img src="images/icon.png" width="96" alt="App icon: a black knight">

# Chess Trainer

Learn two sharp openings as Black, watch chess.com games with engine arrows,<br>and go over any game afterwards. An iPhone app in one web page.

<img src="images/learn.png" width="24%" alt="A Stafford Gambit line on the board with a note about the move"> <img src="images/live.png" width="24%" alt="A live game with arrows for the three best moves and a rating for the last move"> <img src="images/review.png" width="24%" alt="A finished game with a rating for its moves"> <img src="images/menu.png" width="24%" alt="The menu with the openings and tools">

</div>

## What it does

- **Teaches openings.** The Englund Gambit and the Stafford Gambit, line by line. Read a line, play it with hints, then play it from memory.
- **Follows live games.** Type a chess.com game number to see each move as it's played, with arrows for the best replies. You need to sign in to chess.com inside the app.
- **Rates every move.** Stockfish runs on the phone, marks good moves and mistakes, and says why.
- **Reads boards from photos.** Point the camera at a board on a screen or in a book. It reads flat, printed-style pieces, not real 3D ones.
- **Shows pro events.** Current broadcasts from Lichess.

The arrows are for watching. The app won't show them for a game you're playing on chess.com until it's over.

## Try it

Download [`index.html`](index.html) and open it in a browser. The openings, analysis and board photos work there without a connection. Live chess.com games only work in the iPhone app.

## How updates work

The app checks `version.json` here. If the number is higher than its own, it downloads `index.html`, checks it against the SHA-256 in that file, and offers the new version.

## Credits

| Part | By | Licence |
| --- | --- | --- |
| Engine | [Stockfish.js 19](https://github.com/nmrugg/stockfish.js), unchanged | GPL v3, see [`stockfish-COPYING.txt`](stockfish-COPYING.txt) |
| Chess rules | [chess.js](https://github.com/jhlywa/chess.js), Jeff Hlywa | BSD-2, see [`chess.js-LICENSE`](chess.js-LICENSE) |
| Pieces | Colin M.L. Burnett | GPL v2+ / CC BY-SA 3.0 |
| Sounds | Enigmahack, from [Lichess](https://github.com/lichess-org/lila/tree/master/public/sound/sfx) | AGPL v3+ |

Not connected to chess.com or Lichess.
