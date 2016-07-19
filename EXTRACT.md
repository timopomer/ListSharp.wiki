##### EXTRACT
```
EXTRACT COLLUM[(NUMB)] FROM (ROWS) SPLIT BY [(STRG)]
```
splits each line of a ROWS variable into multiple segments by a given parameter and extracts the collum asked for

###### *example usage:*
```
ROWS LeftSide = EXTRACT COLLUM[1] FROM ALLROWS SPLIT BY [":"]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/EXTRACT.ls

___

###### *study the code:*
```
ROWS combinedcharnum = {"a:1","b:2",":3"}

ROWS onlynums = EXTRACT COLLUM[2] FROM combinedcharnum SPLIT BY [":"]
//splits each line in combinedcharnum by ":" and takes the second collum. from "a:1" -> {"a","1"} -> only "1" is kept
SHOW = onlynums
//output will be {"1","2","3"}
```