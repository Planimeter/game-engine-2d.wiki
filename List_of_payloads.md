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
| `viewportWidth` | `number` |
| `viewportHeight` | `number` |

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
| `entIndex` | `number` |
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
| `id` | `number` |

playerMove
----------

| Name | Type |
| ---- | ---- |
| `position` | `vector` |

playerPickup
------------

| Name | Type |
| ---- | ---- |
| `item` | `entity` |

sayText
-------

| Name | Type |
| ---- | ---- |
| `text` | `string` |

serverInfo
----------

| Name | Type |
| ---- | ---- |
| `region` | `string` |

upload
------

| Name | Type |
| ---- | ---- |
| `filename` | `string` |
| `file` | `string` |
