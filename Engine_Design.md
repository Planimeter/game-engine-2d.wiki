Engine Design
=============

Dependencies
------------

### Lua 5.1.5 (LuaJIT)

* Grid extends Lua's standard libraries with
[lauxlib](https://github.com/Planimeter/lauxlib)
* Grid uses classes with [lclass](https://github.com/andrewmcwatters/lclass)

### LÖVE

* Grid uses LÖVE as its framework
* Grid overrides `require` with [love-require](https://github.com/Planimeter/love-require) to add live
reloading
* Grid uses [love-conf](https://github.com/Planimeter/love-conf) as its
configuration file
* Grid overrides methods from and extends LÖVE's modules with
[love-graphics](https://github.com/Planimeter/love-graphics) and
[love-window](https://github.com/Planimeter/love-window)

### Other

* Grid adds common game development classes with
[common](https://github.com/Planimeter/common)

Project Structure
-----------------

See [Project Structure](Project_Structure)