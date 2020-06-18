# Bungeecord
Setting up BungeeCord with eTTT is very easy.<br>
The globallobby will be the waiting-lobby of your bungeecord Server.<br>
After bungeecord is enabled you wont have to set a lobbylocation for every arena you create.
## config.yml:
```
bungeecord:
   enabled: true # <- Set this to true
   voting: true # <- Set this to true if you want map voting, otherwise it will be random
   lobbyserver: Lobby-1 # <- Set this to your Fallback Server
   players:
     min: 4
     max: 24
```
**Make sure that all arenas have the same min and max as in the bungeecord configuration!**<br>

To set custom display items and display names for the votemenu you can use `/ttt-setup setdisplayitem <name> <material>` and `/ttt-setup setdisplayname <name> <material>`