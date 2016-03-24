##### ADD

`ADD[(VAR),(VAR),....] TO (ROWS)`

adds ROWS/STRG variables to a single ROWS variable

###### *example usage:*
```
ROWS AllMyCompliments = ADD["Handsome person",morecompliments] TO AllMyCompliments
```
___
###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/ADD.ls

___

###### *study the code:*
```
ROWS a = {"1","2","3"}
ROWS b = {"4","5"}

ROWS c = ADD[a,b,"Lets go!"] TO c
SHOW = c
//output is {"1","2","3","4","5","Lets go!"}
```