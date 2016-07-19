##### COMBINE
```
COMBINE[(ROWS),(ROWS),...] WITH [(STRG)]
```
combines requested ROWS next to each other with a certain string in between the lines

###### *example usage:*
```
ROWS BothSides = COMBINE[RIGHTSIDE,LEFTSIDE] WITH ["<>"]
```
___
###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/COMBINE.ls

___

###### *study the code:*
```
ROWS a = {"a","b","c"}
ROWS b = {"1","2","3"}
ROWS c = COMBINE[a,b] WITH [" character number:"]
SHOW = c
//creates new ROWS where a and b are next to one another, connected by "character number:"
//output is {"a character number:1","b character number:2","c character number:3"}

```