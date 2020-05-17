onPlayerSay() *Server*
=============

The **onPlayerSay** callback is ran on the server when a player says something, either with
the <kbd>say</kbd> console command, or in the chat HUD element. Returning `false` from this
callback prevents the player from speaking, which can be useful for features like chat
commands or profanity filters.

Source
------

[`game/server/init.lua`](https://github.com/Planimeter/grid-sdk/blob/v9.0.1/game/server/init.lua#L36)

Parameters
----------

| Name      | Type   | Description      |
| --------- | ------ | ---------------- |
| `player`  | player | Player who spoke |
| `message` | string | Chat message     |
