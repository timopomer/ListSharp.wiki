##### GETRANGE
```
GETRANGE (STRG|ROWS) FROM [(NUMB)] TO [(NUMB)]
```
gets range of characters from a STRG/ROWS variable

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