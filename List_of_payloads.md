List of payloads
================

chat
----

| Name | Type |
| ---- | ---- |
| `entity` | `entity` |
| `message` | `string` |

clientInfo
----------

| Name | Type |
| ---- | ---- |
| `graphicsWidth` | `float` |
| `graphicsHeight` | `float` |

concommand
----------

| Name | Type |
| ---- | ---- |
| `name` | `string` |
| `argString` | `string` |

download
--------

| Name | Type |
| ---- | ---- |
| `filename` | `string` |

entityRemoved
-------------

| Name | Type |
| ---- | ---- |
| `entity` | `entity` |

entitySpawned
-------------

| Name | Type |
| ---- | ---- |
| `classname` | `string` |
| `entIndex` | `float` |
| `networkVars` | `typelenvalues` |

kick
----

| Name | Type |
| ---- | ---- |
| `message` | `string` |

networkVarChanged
-----------------

| Name | Type |
| ---- | ---- |
| `entity` | `entity` |
| `networkVars` | `typelenvalues` |

playerInitialized
-----------------

| Name | Type |
| ---- | ---- |
| `player` | `entity` |
| `id` | `float` |

playerMove
----------

| Name | Type |
| ---- | ---- |
| `position` | `vector` |

playerUse
---------

| Name | Type |
| ---- | ---- |
| `entity` | `entity` |
| `value` | `string` |

sayText
-------

| Name | Type |
| ---- | ---- |
| `text` | `string` |

serverInfo
----------

| Name | Type |
| ---- | ---- |
| `map` | `string` |

upload
------

| Name | Type |
| ---- | ---- |
| `filename` | `string` |
| `file` | `string` |

usercmd
-------

| Name | Type |
| ---- | ---- |
| `commandNumber` | `float` |
| `move` | `vector` |
| `buttons` | `float` |

voice
-----

| Name | Type |
| ---- | ---- |
| `data` | `string` |
