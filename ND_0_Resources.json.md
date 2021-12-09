### EnableFuelstationManagement

takes values 0/1, disable/enable fuel station management

### EnableWellManagement

takes values 0/1, disable/enable wells management

### Wells

takes object which represents default well setting created on first server run

* DefaultAmmount: takes float number. This value represents ammount of water when is initialized (in milliliter)
* DefaultAmmountMax: takes float number. Max well capacity (in milliliter)
* DefaultRefreshPerRestart: takes float number. Amount of liquied (in milliliter) added every server restart if is the condition below true
* DefaultChanceRefresh: takes float number 0 - 1. 1 means 100 % chance for adding liquid at server start

### Fuelstations

takes object which represents default fuel station setting created on first server run

* DefaultAmmount: takes float number. This value represents ammount of fuel when is initialized (in milliliter)
* DefaultAmmountMax: takes float number. Max well capacity (in milliliter)
* DefaultRefreshPerRestart: takes float number. Amount of liquied (in milliliter) added every server restart if is the condition below true
* DefaultChanceRefresh: takes float number 0 - 1. 1 means 100 % chance for adding liquid at server start