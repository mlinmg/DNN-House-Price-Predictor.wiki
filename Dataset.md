**The dataset used in this project is scraped off the main italian real estate website. All the price are scraped during the timeframe 12/22 - 2/23**
***

## Description of the dataset
The filelds(labels) used for this project are:
* Locali = _int_, the number of room in the house
* Superficie = _int_, the total surface of the house
* Bagni = _int_, the number of bathroom
* Contratto = _str_, the type of contract(sell, rent, lease...)
* Tipologia = _str_, the type of house(flat, mono-family, condo...)
* Piano = _int_, the floor of the house
* PostoAuto = _int_, the number of parking spot
* target = _int_, the price of the house
* SpeseCondominiali = _int_, monthly expenses
* Stato = _str_, state of the building
* EfficenzaEnergetica = _int_, energy efficency value
* Riscaldamento = _str_, type of heating in the house
* City = _str_, city name
* AnnoDiCostruzione = _str_, year of construction
* Climatizzazione = _str_, type of climatization

***
## Preprocessing of the data

The dataset file is preprocessed by the script called _DatasetPreprocessing.py_, the main functions of the script are:
1. Substitution of all the letters/symbols in the only numeric fields
2. Checking for rows with foundamentals labels empty, and deleting them
3. Filling the remainig rows empty labels by different method such as mean or Med
4. Adding for each data the main activities near them, by calling the google map API and retrieving the fist two elements by distance
