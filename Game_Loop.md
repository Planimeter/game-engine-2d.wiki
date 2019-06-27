Game Loop
=========

```lua
.
├── engine.update()
│   ├── game.update()
│   ├── entity.getAll() => entity:update()
│   ├── map.update()
│   └── network.update()
│       └── engine.onTick()
│           ├── game.onTick()
│           └── entity.getAll() => entity:onTick()
└── gui.update()
```
