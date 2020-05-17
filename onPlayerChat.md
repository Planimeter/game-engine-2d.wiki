onPlayerChat() *Shared*
==============

The **onPlayerChat** callback is ran when a player says something, either with
the <kbd>say</kbd> console command, or in the chat HUD element.

Source
------

[`game/client/init.lua`](https://github.com/Planimeter/grid-sdk/blob/v9.0.1/game/client/init.lua#L78)

Parameters
----------

| Name      | Type   | Description      |
| --------- | ------ | ---------------- |
| `player`  | player | Player who spoke |
| `message` | string | Chat message     |
