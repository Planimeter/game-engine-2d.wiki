Game Loop
=========

<div class="alert alert-info" role="alert">
  **HC SVNT DRACONES**  
  <p class="mb-0">
    This article outlines engine-level behavior. The following information is
    best suited for engine modders rather than game developers.
  </p>
</div>

`engine/init.lua`
1. *Client* [engine.client.update()](engine.client.update)
    1. *Client* [game.client.update()](game.client.update)
    2. *Shared* [entity:update()](entity.update)
    3. *Shared* [map.update()](map.update)
    4. *Client* [network.update()](network.update)
2. *Server* [engine.server.update()](engine.server.update)
    1. *Client* [game.server.update()](game.server.update)
    2. *Shared* [entity:update()](entity.update)
    3. *Shared* [map.update()](map.update)
    4. *Client* [network.update()](network.update)
3. *Client* [gui.update()](gui.update)
