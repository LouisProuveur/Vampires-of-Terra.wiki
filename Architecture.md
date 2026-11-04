# Introduction

On this page, you will find information regarding the software architecture of the game. This page represents the specification of the software, what it should do and why. It also describes the requirements, design and semantics of the software.

# General Architecture

The game is structured as a frontend-backend architecture, where the frontend manages information display and retrieval with the user and the backend manages the state of the games.

The frontend and the backend use two main channels to communicate: a REST API and a websocket communication channel. The REST API is used to create, join or connect to games while the websocket channel is used to communicate information during a game.

The games are short-lived and there are not any interactions between a game and the next. For that reason, there is no need for any persistent data and therefore no need for any kind of database.

# REST API

## API actions

The REST API allows users to create, join or connect to a game. These three actions do the following:

* create: create a new game instance in the server, the player who created the game is added to the game as the host
* join: join an already existing game instance, the player who created the game is added to the game
* connect: upgrade the http connection to a websocket connection associated to a player within the game

## API endpoints

The REST API provides one endpoint per action: `/create`, `/join` and `/connect/<game_id>`

### create endpoint

The `/create` endpoint only accepts `POST` request, it expects the following payload:

```json
{
    "game_id":     id of the game to create
    "password":    password for the game
    "player_id":   name used in game by the host player
    "max_players": maximum number of players who can join this game
}
```

On success, it responds with the following structure:

```json
{
    "message": message for the user
    "token": JWT for authenticating the user, bound to a single game instance
}
```

On failure, it responds with the following structure:

```json
{
    "error": reason for error
}
```

The different HTTP status code it can respond with are:
* 200 OK: game successfully created
* 400 Bad Request: the request payload did not match expected output
* 500 Internal Server Error: internal failure preventing game creation
* 409 Conflict: a game with this ID already exists

### join endpoint

The `/join` endpoint only accepts `POST` requests. It expects the following payload:
```json
{
    "game_id":     id of the game to create
    "password":    password for the game
    "player_id":   name used in game by the host player
}
```

On success, it responds with the following structure:

```json
{
    "message": message for the user
    "token": JWT for authenticating the user, bound to a single game instance
}
```

On failure, it responds with the following structure:

```json
{
    "error": reason for error
}
```

The different HTTP status code it can respond with are:
* 200 OK: game successfully created
* 400 Bad Request: the request payload did not match expected output
* 404 Not Found: there are no game with the requested ID
* 401 Unauthorized: the provided password is not valid for the game
* 500 Internal Server Error: internal failure preventing game creation
* 409 Status Conflict: player name already taken and/or game is full
* 410 Gone: game has been closed

### connect API

The `/connect/<id>` endpoint only accepts `GET` requests, where `<id>` is the game the player is trying to connect to. This endpoint upgrades the connection to a websocket connection given that conditions are met.

The server will then wait for 5 seconds for client authentication. If the client fails to provide a valid token for the game it just connected to within these 5 seconds, the connection will be aborted.

If the connection is not upgraded: the server can respond with the following HTTP status code:
* 404 Not Found: game with ID `<id>` does not exist

## API payload validation

The different values that can be passed to the API go through different validators. Any deviation from these specifications will result in a 400 Bad Request response from the server.

* game_id: required, alphanumeric, between 1 and 10 runes
* password: required, between 1 and 72 characters
* player_id: required, latin or numeric characters including `-` and `_`, between 1 and 24 runes
* max_players: required, number between 1 and 24

# Websocket specification

The websocket communications take place as exchanges of events, where an event is has a type and a payload. An event is represented as json data with the following structure:

```json
{
    "type": integer representing the type of event
    "payload": json data representing the payload
}
```

## Private Message Event (Type = 1)

The first type of event is the private message: a message destined to a specific subset of the players. When the backend receives such an event, it will forward its message to all the players specified in the event.

The payload of a private message must have the following structure:

```json
    "to": list of the players that should receive the message
    "from": name of the player who sent the message
    "message": the message
```

NOTE: from is overridden by the server to prevent spoofing, the field will be replaced by the name of the player associated with the connection that sent the original message

## Broadcast Message Event (Type = 2)

The second type of event is the broadcast message: a message destined to all the players in the game. When the backend receives such an event, it will forward its message to all players connected to the game.

The payload of a broadcast message has the following structure:
```json
    "from": optional, name of the player who sent the message
    "message": the message
```

NOTE: from is overridden by the server to prevent spoofing, the field will be replaced by the name of the player associated with the connection that sent the original message

# Backend

The backend is the center-piece of the whole architecture. It is the source of truth regarding the state of the game and the place where all transactions and exchanges happen. 