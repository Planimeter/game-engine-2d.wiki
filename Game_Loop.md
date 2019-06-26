Game Loop
=========

<div class="alert alert-info" role="alert">
  <h4 class="alert-heading">HC SVNT DRACONES</h4>
  <p class="mb-0">
    This article outlines engine-level behavior. The following information is
    best suited for engine modders rather than game developers.
  </p>
</div>

`engine/init.lua`
1. *Shared* [entity:update()](entity.update)
2. *Client* [engine.client.update()](engine.client.update)
3. *Server* [engine.server.update()](engine.server.update)
4. *Client* [gui.update()](gui.update)
