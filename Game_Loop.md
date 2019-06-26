Game Loop
=========

<div class="alert alert-info">
  **HC SVNT DRACONES**  
  This article outlines engine-level behavior. The following information is best
  suited for engine modders rather than game developers.
</div>

`engine/init.lua`
<ul>
  <li>*Shared* [love.update()](https://love2d.org/wiki/love.update)</li>
  <ul>
    <li>*Shared* `entity:update( timestep )`</li>
    <li>*Server* `engine.server.update( timestep )`</li>
    <li>*Server* `engine.client.update( timestep )`</li>
    <li>*Client* `gui.update( dt )`</li>
  </ul>
</ul>
