# Requests
This page contains a detailed overview of all requests that can be sent to the API.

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
