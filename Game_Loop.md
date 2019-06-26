Game Loop
=========

<div class="alert alert-info">
  **HC SVNT DRACONES**  
  This article outlines engine-level behavior. The following information is best
  suited for engine modders rather than game developers.
</div>

`engine`
* *Shared* `love.update( dt )`
    * *Shared* `entity:update( timestep )`
    * *Server* `engine.server.update( timestep )`
    * *Server* `engine.client.update( timestep )`
    * *Client* `gui.update( dt )`
