1. This trader items config file is generated itself at first server run.
1. It contains all generated tradable items determined by your types.xml. Any item added to economy having "nominal" value higher than 0 will have added to this file at first server run. 
1. This data is used for creating traders warehouses. It is also generated automatically at first server run or adding new trader mission too ([Example_Trader.json](https://github.com/AlPepino/Next-Days/wiki/Example_Trader.json)).
1. It isn't synchronized to client. Any overriding must be done through manually created config file [Items.json](https://github.com/AlPepino/Next-Days/wiki/Items.json)

### CategoryID

takes any integer. Must be unique.

### Tag

takes string value, which represents label for whole group set. It is used for declaring available categories at trader ([Example_Trader.json](https://github.com/AlPepino/Next-Days/wiki/Example_Trader.json)).

### Groups

takes string value, which represents group name (level 0 at trader menu)

### Category

takes string value, which represents category name (level 1 at trader menu)

### SubCategory

takes string value, which represents subcategory name (level 0 at trader menu)

### Restock

takes positive integer representing added item per restocking event. 0 means no restocking = realistic model.

### RestockCap

takes positive integer representing restocking cap. 

### StockCap

takes positive integer representing warehouse cap. 

### SellingRatioMin

takes positive real number. See below how is used in "price calculation"

### SellingRatioMax

takes positive real number. See below how is used in "price calculation"

### BuingRatioMin

takes positive real number. See below how is used in "price calculation"


***

**Price calculation**

* BP = _final buing price_
* SP = _final selling price_
* PoI = _default price of item from TraderItemsPrices.json_
* CoI = _count of item in storage from TraderStock.json_
* Dis = _discount determined by player's reputation level. It is calculated on condition when sellingRatioMin != 0_

> if (stockCap == 0)

`BP = PoI * (1 - Dis) * quantity * health`

`SP = PoI * (SellingRatioMin + Dis) * quantity * health`

> if (stockCap > 0)

`PRICE = PoI - CoI * (((1 - BuingRatioMin) * PoI) / stockCap)`

`BP = PRICE * (1 - Dis) * quantity * health`

`maxSP = SellingRatioMax * PRICE`

`minSP = SellingRatioMin * PRICE`

`SP =  maxSP - CoI * (maxSP - minSP) /  stockCap`

`SP =  SP * (1 + Dis) * quantity * health`