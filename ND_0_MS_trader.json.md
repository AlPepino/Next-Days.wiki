### GiftToNewPlayer

takes an array of three integers. First element represents ID currency. Second element represents ammount +/-. Third element represents maturity in days. So you are able to give new connected player some gift or debt, it is up to you. 

### TraderRestockingPerTime

takes any positive integer which represents time period in seconds for restocking goods and traders money.

### BankProfit

takes any positive real number which represents bank profit from every realized trade case (buying/selling)

### BankLoanLimitPerAssets

takes any positive real number which represents bank loan limit for player by  bank assets. Bank assets consists of  players deposits and traders balance.

### BankLoanInterestPerDay

takes any positive real number which represents loan interest per day. In case of a period longer than one day the final interest is estimated 

= period count * BankLoanInterestPerDay ^ -0.2

### PlayerDepositLimit

takes any positive integer which represents player's deposit limit.

### PlayerLoanLimit

takes any positive integer which represents player's loan limit. Final loan limit is determined by minimal value of PlayerLoanLimit and BankLoanLimitPerAssets.  