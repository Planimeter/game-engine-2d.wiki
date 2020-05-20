onPlayerUse() *Server*
=============

The **onPlayerUse** callback is ran when a player uses an entity. Returning
`false` from this callback prevents the player from using the entity.

Source
------

[`game/server/init.lua`](https://github.com/Planimeter/grid-sdk/blob/v9.0.1/game/server/init.lua#L40)

Parameters
----------

| Name      | Type   | Description                                          |
| --------- | ------ | ---------------------------------------------------- |
| `player`  | player | Player who used an entity                            |
| `entity`  | entity | Entity used                                          |
| `value`   | string | An optional value describing how the entity was used |
