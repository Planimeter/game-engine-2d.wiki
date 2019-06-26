Game Loop
=========

Client
------

1. *Client* [engine.client.update()](engine.client.update)
    1. *Client* [game.client.update()](game.client.update)
    2. *Shared* [entity:update()](entity.update)
    3. *Shared* [map.update()](map.update)
    4. *Client* [network.update()](network.update)
        1. *Client* [entity:onTick()](entity.onTick)
2. *Client* [gui.update()](gui.update)

Server
------

1. `engine`
  * *Server* [engine.server.update()](engine.server.update)
    1. *Server* [game.server.update()](game.server.update)
    2. *Shared* [entity:update()](entity.update)
    3. *Shared* [map.update()](map.update)
    4. *Server* [network.update()](network.update)
        1. `engine.shared.entities.entity`
          * *Server* [entity:onTick()](entity.onTick)
