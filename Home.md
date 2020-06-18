# Welcome to the eTTT wiki!
To the right you can see all the Wiki pages.
# FAQ
_What Spigot/Minecraft Versions are supported?_<br>
`eTTT supports 1.13+, for lower versions please use the older MTTT`

_Which Addons/external Plugins are supported?_<br>
`eTTT supports CorpsesReborn (1.13-1.14.2), PlaceholderAPI and CrackShot. The old MTTT Addons are not compatible with eTTT.`

_Is eTTT comaptible with MTTT?_<br>
`You have to reconfigure eTTT from the ground up. I also don't recommence using both on one server.`

_What are the major differences between MTTT and eTTT?_<br>
`eTTT doesn't need any addons for full BungeeCord support including mapvoting. There may be some small featues missing in eTTT compared to MTTT (more on the Wiki-Page "MTTT vs eTTT")`

# Installation

1. Install eTTT in your /plugins folder. It has no dependencies.
2. Restart or reload your server.
3. Execute `/tttsetup`. This will give you an overview of all the commands you will need.
4. Use `/tttsetup create <name> <min players> <max players>` to create your first arena. You can always check `/tttsetup check <name>` to see your progress in setup.
5. Set the global lobby. This is the place where players get teleported to after an game. (`/tttsetup setgloballobby`)
6. Next, set the lobby of the specific arena. Do this using `/tttsetup setlobby <name>`
7. Then you need as many spawnpoints as you set as maximum players (or more). You can add a spawn by doing `/tttsetup addspawn <name>`
8. Now you can set the area of the arena. Enter `/tttsetup getmarkertool` to set the boundaries of the arena like you would do with WorldEdit. Then save the boundaries using `/tttsetup savearenaarea <name>`
9. Now you can use `/tttsetup check <name>` again to see if everything is ready to be loaded.
10. Load your arena using `/tttsetup load <arena>`
11. Use `/ttt join <name>` to join the game.

Read the Wiki-page "Tester Setup" to setup a Traitortester
