File contains declared NPC quests (object array). 

Object has these variables:

### type

reserved keyword. Possible values are:

* `noradiation` or `static` alternatively - despawning trigger: mission lifetime
* `noradiationMission` or `mission` alternatively - extra despawning trigger: all creatures are dead
* `radiation` - despawning trigger: mission lifetime
* `radiationMission` - extra despawning trigger: all creatures are dead
* `carAccident` - extra despawning trigger: the car is retaken
* `trader` - extra despawning trigger: all traders are dead
* `fuelstation` - extra despawning trigger: the fuel reserves are drained

### name

mission file name