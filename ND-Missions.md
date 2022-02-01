This mod is a successor of my previous mod Radiation Zone. It brings more mod compatibility and improve all features as well. It offers a lot but also require some skills to set up it correctly. 

Unfortunately  there is no back compatibility with Radiation Zone or Next Days either! And definitely don't run these mods together!

# MOD SCHEME

![Scheme](https://github.com/AlPepino/Next-Days/blob/main/ND_Missions_scheme.png)

# MOD FEATURES

* unique missions system which gives you an option to spawn mission dynamically with any structures, items or creatures  during gameplay. You can even make your own complete missions scenario. These missions type are supported now:
  * static (despawning trigger: mission lifetime)
  * static / radiation mission (extra despawning trigger: all creatures are dead)
  * trader (extra despawning trigger: all traders are dead)
  * car accident (extra despawning trigger: the car is retaken)
  * fuel station (extra despawning trigger: the fuel reserves are drained)
* radiation
  * items to helping survive in radiation like anti-radiation pills, Geiger-Counter
  * radiation diseases
  * contaminated items (contaminated water) while staying in radiation zone. Decontamination items by shower
  * degrading items while staying in very strong radiation zone
* trader system which works like in real. Traders has own cash and supplies
  * CZK and USD currency
  * vehicle keys
* banking system 
  * added ATM and payment card
  * multi-currency support
  * floating exchange rate determined by global bank balance
  * ATM accessible by payment card (withdraw, deposit, loans etc.)
  * making hunt on debtors
* basic Role-Playing
  * option to repair items to pristine
  * masks prevents consuming
  * vehicles management like: vehicle properties, locking/lockpicking vehicles and requiring key to engine car on
  * resources managemnt of wells and fuel stations. No infinite amount of these strategic liquids anymore!
* server notifications
* gameplay info panel
* character info panel

# MOD STRUCTURE

> I added tag for each folder/file in this structure to make you clear which folder/file is created automatically [A] and wchich one manually [M]. 

* Next-Days [A]
* * Exports [A]
* * MissionSystem [A]
* * * [Missions.json](https://github.com/AlPepino/Next-Days/wiki/Missions.json) [A]
* * * * [Example_Static.json](https://github.com/AlPepino/Next-Days/wiki/Example_Static.json) [M]
* * * * [Example_Static_AI.json](https://github.com/AlPepino/Next-Days/wiki/Example_Static_AI.json) [M]
* * * * [Example_Radiation.json](https://github.com/AlPepino/Next-Days/wiki/Example_Radiation.json) [M]
* * * * [Example_CarAccident.json](https://github.com/AlPepino/Next-Days/wiki/Example_CarAccident.json) [M]
* * * * [Example_Trader.json](https://github.com/AlPepino/Next-Days/wiki/Example_Trader.json) [M]
* * * * [Example_FuelStation.json](https://github.com/AlPepino/Next-Days/wiki/Example_FuelStation.json) [M]
* * * * [Example_ScenarioA2.json](https://github.com/AlPepino/Next-Days/wiki/Example_ScenarioA.json) [M]
* * * * [Example_ScenarioA1.json](https://github.com/AlPepino/Next-Days/wiki/Example_ScenarioA1.json) [M]
* * * * [Example_ScenarioA2.json](https://github.com/AlPepino/Next-Days/wiki/Example_ScenarioA2.json) [M]
* * * [MissionsList.json](https://github.com/AlPepino/Next-Days/wiki/MissionsList.json) [M]
* * * [ProtectionBonuses.json](https://github.com/AlPepino/Next-Days/wiki/ProtectionBonuses.json) [A]
* * * [NPCquests.json](https://github.com/AlPepino/Next-Days/wiki/NPCquests.json) [M]
* * * [MissionsLootTable.json](https://github.com/AlPepino/Next-Days/wiki/MissionsLootTable.json) [M]
* * * [Vehicles.json](https://github.com/AlPepino/Next-Days/wiki/Vehicles.json) [M]
* * Notification [A]
* * * InfoSites [A]
* * * * [m0_ENG.json](https://github.com/AlPepino/Next-Days/wiki/m0_ENG.json) [A]
* * * * [sites.json](https://github.com/AlPepino/Next-Days/wiki/sites.json) [A]
* * * Messages [A]
* * * * [messagees.json](https://github.com/AlPepino/Next-Days/wiki/messagees.json) [A]
* * Players [A]
* * * BankAccounts [A]
* * * * [1.json](https://github.com/AlPepino/Next-Days/wiki/1.json) [A]
* * * * [BankBalance.json](https://github.com/AlPepino/Next-Days/wiki/BankBalance.json) [A]
* * * * [PlayersBalance.json](https://github.com/AlPepino/Next-Days/wiki/PlayersBalance.json) [A]
* * * PlayersID [A]
* * * * [PlayersID.json](https://github.com/AlPepino/Next-Days/wiki/PlayersID.json) [A]
* * * [01234567890123456.json](https://github.com/AlPepino/Next-Days/wiki/01234567890123456.json) [A]
* * Resources [A]
* * * Fuelstations[A]
* * * * [12344.json](https://github.com/AlPepino/Next-Days/wiki/12344.json) [A]
* * * Wells[A]
* * * * [12345.json](https://github.com/AlPepino/Next-Days/wiki/12345.json) [A]
* * Trader [A]
* * * [CarConfigurator.json](https://github.com/AlPepino/Next-Days/wiki/CarConfigurator.json) [M]
* * * [Categories_NOTSYNC.json](https://github.com/AlPepino/Next-Days/wiki/Categories_NOTSYNC.json) [A]
* * * [Categories.json](https://github.com/AlPepino/Next-Days/wiki/Categories.json) [M]
* * * [Items_NOTSYNC.json](https://github.com/AlPepino/Next-Days/wiki/Items_NOTSYNC.json) [A]
* * * [Items.json](https://github.com/AlPepino/Next-Days/wiki/Items.json) [M]
* * * [Stock_1.json](https://github.com/AlPepino/Next-Days/wiki/Stock_1.json) [A]
* * [ND_0_MS.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_MS.json) [A]
* * [ND_0_MS_contamined.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_MS_contamined.json) [A]
* * [ND_0_MS_trader.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_MS_trader.json) [A] 
* * [ND_0_notf.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_notf.json) [A] 
* * [ND_0_Resources.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_Resources.json) [A]
* * [ND_0_RP_players.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_RP_players.json) [A]
* * [ND_0_RP_vehicles.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_RP_vehicles.json) [A]
* * [ND_0_RP_vehicles_settings.json](https://github.com/AlPepino/Next-Days/wiki/ND_0_RP_vehicles_settings.json) [A] 
* * [ND_version.json](https://github.com/AlPepino/Next-Days/wiki/ND_version.json) [A] 

***

# SERVER INSTALLATION
1. Make sure to copy file "AlPepino_v2.bikey" to keys folder
2. Copy "Next-Days" folder from addon to your server profile folder. There are 2 missions pack available so far. One for Chernarus map and second for Namalsk map. 
   1. Chernarus map: copy contents from ServerFiles/Chernarus to your server profile folder
   1. Namalsk map: copy contents from ServerFiles/Namalsk to your server profile folder
3. Paste file content from Extras/AddToTypes.xml to your types.xml
4. Start the server and let it run for a while. All remaining necessary files will be created at this first server run. Close the server. Ignore any crashes generated in logs during this first run.
5. That's all. If you are use default mission pack (just for Chernarus) I recommend you to set up the server according these hints below!

## HINTS

1. Disable these DayZ events in file `mpmissions/dayzOffline.chernarusplus/db/events.xml`:
  * StaticContaminatedArea
  * StaticHeliCrash
2. Reduce spawning items like silencers, NVG in your types.xml

## DEFAULT MISSIONS SET (CHERNARUS)

Game economy is focused on:

* CZK is a common currency in this world and is used for business transactions in Sobor and Petrovka
* USD is rare currency is used for buying most valuables items like NVG, silencers, mines, grenades and top weapons as well (Black market and Prison trader)
* You should have two option how to get the best gear. 1) Getting it from dangerous location 2) Buying it in Black market
* gasoline is very rare

### Sobor/Petrovka traders

There are available common goods here. (in CZK)

### Black market

There are available rare goods here. Allowed buying only except of animals bones.(in USD)

### Prison - Prison trader

Allowed selling only. (in USD)

### Helicrashes

Mission was reworked! Loot: top weapons, ammo, mags, silencers, NVG, NBC suits, medics

### Contaminated area Tissy

Mission was reworked! Loot: top weapons, ammo, mags, silencers, NVG, NBC suits, medics

### Train accident

Mission was reworked! Loot: weapons, ammo, mags, vehicle

### Bank robbers

Loot: money, picklock, vehicle

### Abandoned camp

Loot: weapons, ammo, mags, money, medic, NBC suit

### Refugee camp

Loot: weapons, ammo, mags, money, medic, NBC suit

### Fuel station

New mission! Loot: gasoline, lockpick
