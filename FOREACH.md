##### FOREACH

`EXTRACT COLLUM[(INT)] FROM (ROWS) SPLIT BY [(STRG)]`

splits each line of a ROWS variable into multiple segments by a given parameter and extracts the collum asked for

###### *example usage:*
```
ROWS LeftSide = EXTRACT COLLUM[1] FROM ALLROWS SPLIT BY [":"]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/EXTRACT.ls

___

```