Docs can be accessed by clicking Requests in the sidebar or clicking [here](https://github.com/pbhak/battleships-api/wiki/Requests).
## Introduction
This wiki provides documentation for the Battleships API.
### Building the API
Initially I started building it with express.js, but decided to switch languages and went with [Sinatra](https://sinatrarb.com/), a Ruby API library, instead.
Building it presented a lot of unique challenges and was pretty fun.

## How to use the API
The API is being hosted on Nest and can be accessed through `https://battleships.pbhak.hackclub.app`.
For the most part (with the exception of `/board`, which is plain text) all responses from the server will be in JSON. \
Due to Sinatra recognizing a trailing slash as a separate endpoint, all endpoints should be used without a trailing slash (ex. `/games` instead of `/games/`).

## The Game
The game is based off of the popular game [Battleship](https://en.wikipedia.org/wiki/Battleship_(game)) and is played with each player having a 10x10 game board (as shown below).

Players will place their ships of various lengths onto their own boards, and opponents will try to guess where on the board the ships have been placed. \
The first player to sink the other player's ships wins. 

In addition to a two player game functionality, this API also adds support for randomized ship placement and randomized attacking, allowing for a match against the computer. 

<img src="https://raw.githubusercontent.com/pbhak/battleships-api/refs/heads/main/assets/empty-board.svg" width="25%" height="25%">

## Errors
Possible HTTP error codes that can be returned by the server are 404 (endpoint does not exist), 400 (invalid request), or 500 (internal server error).
A 404 or 400 error code indicates client-side error, but a 500 error indicates an error in the code itself (please contact me or create an issue on this repo if that happens).