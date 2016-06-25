onPlayerChat() <small class="pull-right">*Shared*</small>
==============

The **onPlayerChat** callback is ran when a player says something, either with
the <kbd>say</kbd> console command, or in the chat HUD element.

Source
------

[`game/client/init.lua`](https://github.com/Planimeter/grid-sdk/blob/master/src/game/client/init.lua#L63)

Parameters
----------

| Name      | Type   | Description      |
| --------- | ------ | ---------------- |
| `player`  | player | Player who spoke |
| `message` | string | Chat message     |
