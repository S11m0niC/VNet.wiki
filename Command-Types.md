There are two types of commands in the VNet scripting language - [setup commands](https://github.com/S11m0niC/VNet/wiki/Setup-Commands), which are executed during startup, and [game commands](https://github.com/S11m0niC/VNet/wiki/Game-Commands), which are executed during gameplay.

When the game launches, it will scan through your script files and execute every setup command. These commands include declarations of characters, backgrounds, sounds, etc., setting the main menu background and music, and other non-gameplay actions.

The first non-setup command in the "game.vnets" script is the starting point of your game. This is the line the engine will begin execution upon starting a new game. From here, the engine will execute "game" commands line by line as the game progresses while ignoring any subsequent setup lines (those were already executed during loading).

Certain commands may be both setup and game commands, meaning they will be executed both during startup as well as during gameplay.