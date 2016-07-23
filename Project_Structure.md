Project Structure
=================

```
.
├── cfg                     -- **Default configuration files**
├── common                  -- Common classes
├── engine                  -- Engine code
│   ├── client              -- Client engine interface
│   │   ├── gui             -- Engine user-interface library
│   │   │   ├── console     -- Console
│   │   │   └── optionsmenu -- Options Menu
│   │   └── network         -- Client network interface
│   ├── server              -- Server engine interface
│   │   └── network         -- Server network interface
│   └── shared              -- Shared engine interface
│       ├── entities        -- Shared engine entity code
│       ├── network         -- Shared network interface
│       ├── path            -- Path interface
│       ├── region          -- Region interface
│       └── socket          -- Threaded LuaSec interfaces
│           ├── http        -- Asynchronous HTTP interface
│           └── https       -- Asynchronous HTTPS interface
├── fonts                   -- **Fonts**
├── game                    -- **Game code**
│   ├── client              -- **Client game interface**
│   │   └── gui             -- **Game user-interface library**
│   │       └── mainmenu    -- **Default main menu**
│   ├── server              -- **Server game interface**
│   └── shared              -- **Shared game interface**
│       └── entities        -- **Shared game entity code**
├── images                  -- **Images**
│   ├── entities            -- **Entity sprites and spritesheets**
│   ├── gui                 -- **User-interface images**
│   └── tilesets            -- **Region tilesets**
├── public                  -- Public libraries
├── regions                 -- **Regions**
├── schemes                 -- **User-interface stylesheets**
├── scripts                 -- Developer scripts
│   └── test                -- Test scripts
├── shaders                 -- **Shaders**
└── sounds                  -- **Sounds**

37 directories
```
