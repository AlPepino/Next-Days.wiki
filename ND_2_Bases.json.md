### EnableLifeTimeManagement

takes values 0/1, disable/enable life time management

### LifeTimeAfterExpiredProtection

takes number representing life time given items within plot pole radius when protection expired

### EnableEstateMenus

takes values 0/1, disable/enable estate menu

### DisablePlacingObjectOutsideClaimedArea

takes values 0/1, disable/enable placing outside of claimed area

### PlacingExceptions

a string array contains class names of object which can be placed outside of claimed area

### EnableRestrictedArea

takes values 0/1, disable/enable restricted areas (disabled placing objects)

### ShowRestrictedAreaOnMap

takes values 0/1, disable/enable showing restricted areas on map

### LabelOfRestrictedArea

label of restricted area

### RestrictedAreas

vector array of positions restricted areas

### TerritoryCurrency

object array where object has these variables:

* Point1: X,Y coordinates of first point of rectangle
* Point2: X,Y coordinates of second point of rectangle
* StockID: ID of Stock_X.json

### DisableNotfYouAreInEnemyTerritory

takes values 0/1, disable/enable notification message when entered enemy territory

### EstateManagementMenu_blur

takes float number in range from 0 to 1

### EstateValuePerCubicMeter

takes integer number representing value per cubic meter 

### BuildingTaxPerCubicMeterPerDay

takes integer number representing tax per cubic meter per day

### FingerprintLockValuePerDoor

takes integer number representing price of fingerprint lock 

### LockProtectionValuePerDoor

takes integer number representing price of improved lock

### DurableDoorsValuePerDoor

takes integer number representing price of durable door

### PriceOfHouseKey

takes integer number representing price of extra house key per door

### PriceOfHouseKey

takes integer number representing price of extra house key (price per door)

### PlotPoleTaxes

object array where object has these variables:

* Radius: radius of claimed area in meters
* LevelRequirements: required reputation level
* Tax: tax
* Validity: validity in days 

### DestructionTimeInPlotPole

object array where object has these variables:

* Items: class name of tool. Value "defualt" is used for all tools
* TimeOwnersON: required time to destroy part when owner is on
* TimeOwnersOFF: required time to destroy part when owner is off

### TimeToBreakageLockTier1

object array where object has these variables:

* TimeOwnersON: required time to destroy house lock when owner is on
* TimeOwnersOFF: required time to destroy house lock when owner is off

### TimeToBreakageLockTier2

object array where object has these variables:

* TimeOwnersON: required time to destroy house lock when owner is on
* TimeOwnersOFF: required time to destroy house lock when owner is off

### IsPossibleToBreakLockTier2

takes values 0/1, disable/enable 

### RaidToolsTier1

object array where object has these variables:

* Item: class name of raid tool to break in house door
* DamagePerHitWhenOwnerIsON: required time to destroy house house lock when owner is on
* DamagePerHitWhenOwnerIsOFF: required time to destroy house house lock when owner is off

### RaidToolsTier2

object array where object has these variables:

* Item: class name of raid tool to break in improved house door
* DamagePerHitWhenOwnerIsON: required time to destroy house house lock when owner is on
* DamagePerHitWhenOwnerIsOFF: required time to destroy house house lock when owner is off



