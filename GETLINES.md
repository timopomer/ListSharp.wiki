##### GETLINES
```
GETLINES (ROWS) [(NUMB),(NUMB) TO (NUMB),....]
```
takes certain rows form a ROWS variable into another ROWS variable

###### *example usage:*
```
ROWS BestLines = GETLINES RIGHTSIDE [1,4 TO 6]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/GETLINES.ls

___

###### *study the code:*
```
ROWS nums = {"1","2","3","4","5","6","7","8","9"}
ROWS bestnums = GETLINES nums [1-3,7,9]
SHOW = bestnums
//output is {"1","2","3","7","9"}
```