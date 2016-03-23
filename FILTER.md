##### FILTERS
```
FILTER (ROWS) IF CONTAINS [(STRG)]
FILTER (ROWS) IF CONTAINSNOT [(STRG)]
FILTER (ROWS) IF IS [(STRG)]
FILTER (ROWS) IF ISNOT [(STRG)]
```
extract certain ROWS if they meet a condition

###### *example usage:*
```
ROWS valueable = FILTER rocks IF CONTAINS ["GOLD"]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/FILTER.ls

___

###### *study the code:*
```
ROWS nums = {"1","2","3","11","22","33","111","222","333"}

ROWS temp = FILTER nums IF CONTAINS ["1"]
//temp is {"1","11","111"}

ROWS temp = FILTER nums IF CONTAINSNOT ["1"]
//temp is {"2","3","22","33","222","333"}

ROWS temp = FILTER nums IF IS ["1"]
//temp is {"1"}

ROWS temp = FILTER nums IF ISNOT ["1"]
//temp is {"2","3","11","22","33","111","222","333"}
```