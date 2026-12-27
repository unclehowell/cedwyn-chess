# cedwyn-chess
Chessboard webapp for cedwyn.bucklerfamily.estate (split from unclehowell/cedwyn chess)

## Deployment

The authoritative source is this split repository. Cloudflare Pages project `bucklerfamily-chess` deploys the `main` branch from this repository, serving the static site from `public/`. The production domains are `chess.bucklerfamily.estate` and `chess-datro.bucklerfamily.estate`.


## Holding to Personal Account

`public/holding-to-personal-account/` is the generic public shell installed by central assembly at apex `/chess/` (slot 10 of 71). Private JSON is imported locally in-browser only and must never be committed. Chessboard source remains for `/arcade/chess/`.
