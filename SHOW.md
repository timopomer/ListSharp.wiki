##### SHOW
```
SHOW = (STRG|ROWS|NUMB)
```
Shows a variable in the output,or all the variables of a certain type by showing ALL/ROWS/STRG

###### *example usage:*
```
SHOW = ALLROWS
SHOW = "We can write what we want here"
SHOW = "ALL"
```
___
###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/SHOW.ls

___

###### *study the code:*
```
ROWS a = {"1","2","3"}
STRG b = "4"
SHOW = a
SHOW = b
//output is {"1","2","3"} and "4"
```