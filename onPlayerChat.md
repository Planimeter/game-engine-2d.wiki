onPlayerChat <small class="pull-right">*Shared*</small>
============

The **onPlayerChat** callback is ran when a player says something, either with
the <kbd>say</kbd> console command, or in the chat HUD element.
<br>
<div class="card card-info">
  <div class="card-header">
    <h3 class="card-title">Parameters</h3>
  </div>
  <div class="card-block">
    <p>
      **Location:** `src/game/init.lua`
    </p>
  </div>

  | Name      | Type   | Description      |
  | --------- | ------ | ---------------- |
  | `player`  | player | Player who spoke |
  | `message` | string | Chat message     |
</div>
