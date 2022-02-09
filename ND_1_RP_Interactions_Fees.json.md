### EnableSales

takes values 0/1, disable/enable discounts for all these fees

### MedicalFees

takes object having these variables:

* EnabledBloodTest: takes values 0/1, disable/enable blood test result when you access medical examination menu
* EnabledCloneDNA: takes values 0/1, disable/enable DNA cloning menu in medical examination menu
* Fee: takes integer number representing fee for accessing medical examination menu
* Bleeding: medical fee for cure
* BrainSick: medical fee for cure
* Commoncold: medical fee for cure
* Influenza: medical fee for cure
* Cholera: medical fee for cure
* Salmonella: medical fee for cure
* WoundInfectionL1: medical fee for cure
* WoundInfectionL2: medical fee for cure
* FoodPoisoning: medical fee for cure
* ChemicalPoisoningL1: medical fee for cure
* ChemicalPoisoningL2: medical fee for cure
* ChemicalPoisoningL3: medical fee for cure
* BrokenArm: medical fee for cure
* BrokenLeg: medical fee for cure
* RadiationSick: medical fee for cure
* FrostbiteSick: medical fee for cure
* Decontamination: medical fee for decontamination
* SaveDNA: medical fee for saving DNA
* RecoverDNA: medical fee for recovering DNA

### LiquidBonuses

takes object array where is declared liquid bonuses when you drunk it. Object has these variables:

* LiquidID: representing ID type of liquid. Some basic liquid types ID are mentioned [here](https://github.com/AlPepino/Next-Days/wiki/ND_0_MS_trader.json#liquidpricelist)
* Energy: takes float number representing energy boost per quantity unit
* Alcohol: takes float number representing alcohol boost per quantity unit
* Radiation: takes float number representing radiation boost per quantity unit
* Toxicity: takes float number representing toxicity boost per quantity unit