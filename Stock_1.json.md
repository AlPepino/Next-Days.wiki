This is most important trader config file. It is generated at first server run by your traders missions ([Example_Trader.json](https://github.com/AlPepino/Next-Days/wiki/Example_Trader.json))

### RequiredCharacterTraits

takes integer representing required character trait. 

Available traits: 

* 0 - all
* 1 - hero
* 2 - bandit

### EnabledInteractions

takes integer representing available NPC interactions. 

Final number must be sum of these numbers: 

* 0 - all contexts menu
* 1 - buing
* 2 - selling
* 4 - buing/selling through bank account 
* 8 - medical examinations
* 16 - spreading rumours

### CurrencyID

takes integer representing trader currency.

Currently available currencies:

* 0 - CZK 
* 1 - USD - default exchange rate is 1 USD / 20 CZK. Real exchange rate in game depends on bank reserves of these currencies.

### Cash

takes integer representing trader cash.

### CashAddingPerRestock

takes integer representing added cash per restock evenent. Cash can be added up to range "CashOptimal".

### CashMinimal

takes integer representing minimum threshold to revaluate prices.

### CashOptimal

takes integer representing minimum threshold to revaluate prices.

### CashAffectsPrices

takes real number. See below for more detail.

### PricelistRatioHero

takes real number representing ratio for changing prices in case of hero character. Default value 1 means default prices. _(It works in ND-Role-Player)_

### PricelistRatioBandit

takes real number representing ratio for changing prices in case of bandit character. Default value 1 means default prices. _(It works in ND-Role-Player)_

### Stock
