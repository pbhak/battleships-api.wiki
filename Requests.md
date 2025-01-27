This page contains a detailed overview of all requests that can be sent to the API.

## POST `/newplayer?name`
Creates a new player, with an optional name.

### Query Parameters
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| name | string | Name of player to create. | Optional |

### Response Format
```
{
    "id": [player id],
    "name": [player name or null]
}
```

## POST `/newgame`
Creates a new game. This request requires a body.

### Request Body Format
```
{
    "players": [
        player1_id,
        player2_id
    ]
}
```

### Response Format
```
{
    "id": [game id],
    "players": [
        player1_id,
        player2_id
    ]
}
```

## POST `/attack/:game/:location`
Attacks a given square. `hit` will be true in the response body if the attacked square was occupied.

### Path Parameters
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| game | integer | ID of the game. | Required |
| location | string | Square to attack. | Required |
### Response Format
```
{
    "hit": [boolean]
}
```

## POST `/place/:game/:start-:end`
Places a ship onto the board, horizontally or vertically.
Ships must be placed in descending order (bigger ships first). \

This means that in order for successful placement, the largest ship (size 5) must be placed first, followed by sizes 4, 3, 3, and 2.

### Path Parameters
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| game | integer | ID of the game. | Required |
| start | string | Starting location to place ship on. | Required |
| end | string | Ending location to place ship on. | Required |

### Response Format
```
{
    "ship_placed": [boolean]
}
```

## POST `/place/:game/random`
Automatically places all ships randomly. If a ship has already been placed, it will be skipped.

### Path Parameters
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| game | integer | ID of the game. | Required |

### Response Format
```
{
    "ships_placed": [boolean]
}
```

## GET `/players`
Returns a list of all players.
### Response Format
```
{
    "players": [number of players],
    "player_id": {
        "name": "player_name"
    },
    ...
}
```

## GET `/games`
Returns a list of all games.
### Response Format
```
{
    "games": [number of games],
    "game_id": {
        "ships_remaining": [ships remaining in game],
        "players": [
            [player 1 id],
            [player 2 id]
        ]
    },
    ...
}
```

## GET `/ships/:id`
Returns a list of all ships for a given game.
The `location` and `hits` arrays in the response body contains strings of each square the ship is placed on and what squares the ship has been hit (e.g. `['a1', 'a2', 'a3']`) or is empty if it is not placed/hit.
If all squares a ship is on has been hit, the ship is marked sunk.

There are 5 main ships in the game:
- Carrier (size 5)
- Battleship (size 4)
- Destroyer (size 3)
- Submarine (size 3)
- Patrol Boat (size 2)

### Path Parameters
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| id | integer | ID of the game to check. | Required |
### Response Format
```
{
    "ship_name": {
        "size": [ship size],
        "location": [],
        "hits": [],
        "sunk": false
    },
    ...
}
```

## GET `/board/:game`
Returns the game board for a given game. 
This is the only request that has a response body in plain text instead of JSON. \
Each square is represented on the board as `_` if it is empty, `o` if it is occupied, and `x` if it is sunk.

### Path Parameters
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| id | integer | ID of the game to check. | Required |
### Response Format
```
    A B C D E F G H I J
1  |_|_|_|_|_|_|_|_|_|_|
2  |_|_|_|_|_|_|_|_|_|_|
3  |_|_|_|_|_|_|_|_|_|_|
4  |_|_|_|_|_|_|_|_|_|_|
5  |_|_|_|_|_|o|o|o|o|_|
6  |_|_|_|_|_|_|_|_|_|_|
7  |_|_|_|_|_|_|_|_|_|_|
8  |_|_|_|_|_|_|_|x|_|_|
9  |_|_|_|_|_|_|_|x|_|_|
10 |_|_|_|_|_|_|_|_|_|_|
```

## DELETE `/delete/:id`
Deletes a game or player. This is irreversible.

### Path Parameters
| Parameter |   Type  | Description | Requirement Type |
| --- | --- | --- | --- |
| id | integer | ID of a game or player to delete. | Required |
### Response Format
If a player ID was entered:
```
{
    "id": [player id],
    "message": ["Player not found" or "Player deleted"]
}
```

If a game ID was entered:
```
{
    "id": [game id],
    "message": ["Game not found" or "Game deleted"]
}
```
