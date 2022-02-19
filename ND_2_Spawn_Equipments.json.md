This file contains custom equipments for players. This feature must be allowed in this file first [ND_2_Spawn.json](https://github.com/AlPepino/Next-Days/wiki/ND_2_Spawn.json)

There are 2 main objects in this file: NewbornSpawn and PlayerSpawn. NewbornSpawn determines start equipments for the new players on your server. And PlayerSpawn determines equipments for regular players according to their reputation level.

## NewbornSpawn 

### Water

Any numbers higher than 0 set up player's hydration

### Energy

Any numbers higher than 0 set up player's energy

### Messages

takes string array declaring messages shown to player after reborn

### Equipments

takes object array where is defined loot for this container.

Object has these variables:

* title - label of loot set declared in this file [MissionsLootTable.json](https://github.com/AlPepino/Next-Days/wiki/MissionsLootTable.json)
* chance - takes real number from 0 to 1. 1 means 100 % chance to create this item

## PlayerSpawn

takes object array where is defined start equipments for regular players according to their reputation level.

Object has these variables:

### RequiredcharacterRole

takes these values:

* 0 - valid set for hero and bandit character
* 1 - valid set for hero character
* 2 - valid set for hero bandit

### RequiredReputationLevel

takes positive integer from 0 to 19. This number represents required reputation level. 

### Water

Any numbers higher than 0 set up player's hydration

### Energy

Any numbers higher than 0 set up player's energy

### Messages

takes string array declaring messages shown to player after reborn

### Equipments

takes object array where is defined loot for this container.

Object has these variables:

* title - label of loot set declared in this file [MissionsLootTable.json](https://github.com/AlPepino/Next-Days/wiki/MissionsLootTable.json)
* chance - takes real number from 0 to 1. 1 means 100 % chance to create this item