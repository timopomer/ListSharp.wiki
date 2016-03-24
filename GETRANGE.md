##### GETRANGE

`GETRANGE (VAR) FROM [(INT)] TO [(INT)]`

gets range of characters from a ROWS/STRG variable

###### *example usage:*
```
STRG first4 = GETRANGE alphabet FROM [1] TO [4]
```
___
###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/GETRANGE.ls

___

###### *study the code:*
```
STRG m = "abcd1234"
STRG b = GETRANGE m FROM [1] TO [4]

SHOW = b
//output is "abcd"
```