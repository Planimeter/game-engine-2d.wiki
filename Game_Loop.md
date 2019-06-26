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
    <li>*Shared* [entity:update()](entity.update)</li>
    <li>*Server* [engine.server.update()](engine.server.update)</li>
    <li>*Server* [engine.client.update()](engine.client.update)</li>
    <li>*Client* [gui.update()](gui.update)</li>
  </ul>
</ul>
