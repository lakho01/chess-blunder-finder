# Chess blunder viewer

Paste a PGN and see your blunders on a board, with what you could have played instead.

- Red or orange arrow: the move you played. Green arrow: the better move.
- Click the suggested moves to watch the better line on the board.
- Plain-words advice, such as "You could have taken the rook on b7 with your bishop".
- Scores on the evaluation bar: yours, and in green what the better move would have given.
- Retry your mistakes: get the position back before each one and find the better move yourself. The engine checks every try, and a wrong try gives you a clue about what to look for and lets you step through how it loses material.
- Says why the better move is better: threats, free pieces, trades, forced king moves and pieces it saves.
- Accuracy score for each player, estimated from the engine's evaluations.
- Win chance graph, mistake list and full move list.
- Stockfish runs in the browser, so games aren't sent to a server.

## Speed

The WebAssembly build of Stockfish runs in up to 4 workers, each checking a different position. Browsers that block WebAssembly use the slower `stockfish.js`.

## Run it

Open it on GitHub Pages, or locally:

    python3 -m http.server

Then go to http://localhost:8000. Opening `index.html` directly may stop the engine from starting.

## Licences

`stockfish.js`, `stockfish-wasm.js` and `stockfish.wasm` are [Stockfish.js](https://github.com/nmrugg/stockfish.js), version 10, under the GPL (see `STOCKFISH-LICENSE.txt`).
`chess.js` is [chess.js](https://github.com/jhlywa/chess.js) 0.13.4 (see `CHESSJS-LICENSE.txt`), with its `export` keywords removed.
