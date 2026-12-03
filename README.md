# Post-Game Review

Paste a finished chess game (PGN) and Stockfish grades every move, entirely in your browser:
move classifications, accuracy for each player, an evaluation graph, best-move arrows,
your own alternative lines with live evaluation, and a "play the best move instead" button.

A FEN shows a single position with its evaluation and best line.

## Engine and license

The analysis engine is [Stockfish](https://github.com/official-stockfish/Stockfish) 19, using the
WebAssembly "lite, single-threaded" build from [stockfish.js](https://github.com/nmrugg/stockfish.js)
v19.0.1 by Nathan Rugg, with that project's pure-JavaScript build as a fallback. The files in `engine/`
are unmodified copies from the `stockfish` npm package, version 19.0.1.

Stockfish is free software licensed under the GNU General Public License v3; see
[`engine/COPYING.txt`](engine/COPYING.txt). Corresponding source code:
https://github.com/nmrugg/stockfish.js/tree/v19.0.1

Move parsing uses [chess.js](https://github.com/jhlywa/chess.js) 0.10.3 (BSD-2-Clause), loaded from cdnjs.
