# Loot.yml
The loot system is different than the one used by MTTT. The version of eTTT uses chests with inventories like in SurvivalGames for example.
```
loot:
   items_per_chest: 5
   chest:
      wooden_sword: 4 #This number is the probability (higher = more often)
   items_per_enderchest: 1
   enderchest:
      iron_sword: 5
items:
   leather_chestplate:
      type: LEATHER_CHESTPLATE
      amount: 1
      displayname: "&cChestplate &8- &7Level &cI"
      enchantments: []
      itemflags: []
   ...
items_crackshot:
   python: "Python"
   grenade: "Grenade"
```
`items` contains default minecraft items while `items_crackshot` contains CrackShot weapon-names. The CrackShot Weapon names are on the right.<br>
The `items_per_...` sets the amount of items that will be put inside of the chest type.