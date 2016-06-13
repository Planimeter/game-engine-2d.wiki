concommand.dispatch()
=====================

<div class="alert alert-warning">
  **It's dangerous to go alone! Read this.**
  This method is used by the engine and is not meant to be called directly.
</div>

<div class="card card-info">
  <div class="card-heading">
    <h3 class="card-title">Parameters</h3>
  </div>
  <div class="card-body">
    **Usage:** `concommand.dispatch( player, name, argString, argTable )`  
    **Returns:** boolean
  </div>

  | Name        | Type   | Description                         |
  | ----------- | ------ | ----------------------------------- |
  | `player`    | player | Player who ran the console command  |
  | `name`      | string | Name of the console command to run  |
  | `argString` | string | Argument string to pass to callback |
  | `argTable`  | table  | Argument table to pass to callback  |
</div>
