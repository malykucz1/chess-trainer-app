<div align="center">

<img src="images/icon.png" width="96" alt="App icon: a chess pawn in false nose, glasses and moustache">

# Swindle Street

**A chess gambit is a con. You give away a pawn, they get greedy, you take the lot.**<br>
A game that teaches you ten of them, and puzzles that get harder as you get better.

Made by **maly**

<img src="images/play.gif" width="300" alt="A trap played from memory: each right move adds money and raises the multiplier, and checkmate pays out">

</div>

## How it plays

Every victim on the street is one opening line. Fool them by playing your moves from memory. Each move you remember pays and raises your multiplier. Hints and slips cost you.

- **One to three minutes a job.** Stop whenever you like. Your place is kept.
- **Walk away or push your luck.** One more victim pays more, but get caught and you lose half.
- **No two jobs alike.** Line-ups, getaways, blackouts, and your own old mistakes back as cold cases.
- **Victims forget you.** After a day, then three, then a week, they're worth full price again. That's what makes the moves stick.
- **No streaks to lose.** Miss a week and nothing is gone.

<div align="center">
<img src="images/street.png" width="24%" alt="The street at night, with the casino where the Stafford Gambit is taught"> <img src="images/wall.png" width="24%" alt="The wall with portraits of everyone you've fooled"> <img src="images/boss.png" width="24%" alt="A boss fight against Stockfish with the boss's nerve running out"> <img src="images/paper.png" width="24%" alt="The morning paper after a good night, with the headline Greed blamed, again">
</div>

## Crack safes, get better

Every safe is a chess puzzle, and there are 9,555 of them. The app finds your level and keeps the next one just hard enough.

- **All mixed up.** Fifteen kinds, from mates and forks to endings, so you have to spot what's there.
- **Wrong move? It shows you why,** then lets you try again.
- **The ones you miss come back** later, until you've cracked them three times.
- **Your own mistakes become puzzles** once you've looked at a finished game.

<div align="center">
<img src="images/safes.png" width="30%" alt="The safes screen with the player's level on the dial"> <img src="images/puzzle.png" width="30%" alt="A puzzle being solved"> <img src="images/report.png" width="30%" alt="A game report with accuracy, a graph and the moves that mattered">
</div>

## The ten gambits

| They play | You answer | Side | Club wins* |
| --- | --- | --- | --- |
| 1.e4 e5 | King's Gambit, 2.f4 | White | 52% |
| 1.e4 c5 | Smith-Morra, 2.d4 cxd4 3.c3 | White | 51% |
| 1.e4 e6 | Milner-Barry, 2.d4 d5 3.e5 and 6.Bd3 | White | 45%† |
| 1.e4 d5 | Tennison, 2.Nf3 | White | 46% |
| 1.d4 d5 | Queen's Gambit, 2.c4 | White | 52% |
| 1.e4 e5 2.Nf3 | Stafford, 2...Nf6 3.Nxe5 Nc6 | Black | 50% |
| 1.e4 e5 2.f4 | Falkbeer, 2...d5 | Black | 51% |
| 1.d4 | Englund, 1...e5 | Black | 48% |
| 1.d4 d5 2.c4 | Albin, 2...e5 | Black | 48% |
| 1.f4 | From's Gambit, 1...e5 | Black | 43% |

<sub>*Games won by the gambit side between 1500 and 1900, draws not included, counted in 832,000 Lichess games from November 2026. †Counted from 3.e5, because few games reach the gambit itself.</sub>

Some of these stop working against strong players, and the game tells you which. It also has a plain, solid reply for the openings no gambit covers.

All 183 lines were checked with Stockfish.

## Also in the app

<img src="images/live.png" width="200" align="right" alt="A live game with arrows for the three best moves">

- **Watch chess.com games live**, with arrows for the best moves.
- **Get a report on a finished game.** Type its chess.com number, or take a photo of it. You get accuracy, the moves that mattered and why, and your slips to fix.
- **Follow chess.com players.** Their ratings, the openings they play, and a report on any of their finished games.
- **Analysis board** with Stockfish running on the phone.
- **Scan a board** from a screen or a book with the camera. Real 3D pieces don't work.
- **Pro events** from Lichess.

The app never helps with a game you're still playing on chess.com.

## Try it

Download [`index.html`](index.html) and open it in a browser. The whole game is in that one file and works offline. Live chess.com games and vibration need the iPhone app.

<br clear="right">

## How updates work

The iPhone app checks `version.json` here. If the number is higher than its own, it downloads `index.html`, checks it against the SHA-256 in that file, and offers the new version. Progress stays on the phone.

## Credits

| Part | By | Licence |
| --- | --- | --- |
| Engine | [Stockfish.js 19](https://github.com/nmrugg/stockfish.js), unchanged | [GPL v3](licences/stockfish-GPLv3.txt) |
| Chess rules | [chess.js](https://github.com/jhlywa/chess.js), Jeff Hlywa | [BSD-2](licences/chess.js-BSD.txt) |
| Pieces | Colin M.L. Burnett | GPL v2+ / CC BY-SA 3.0 |
| Puzzles | [Lichess puzzle database](https://database.lichess.org/#puzzles) | CC0 |
| Piece sounds | Enigmahack, from [Lichess](https://github.com/lichess-org/lila/tree/master/public/sound/sfx) | AGPL v3+ |
| Fonts | Bowlby One, Barlow Semi Condensed | SIL OFL, in [`licences`](licences) |
| Game counts | [Lichess open database](https://database.lichess.org) | CC0 |

Not connected to chess.com or Lichess.
