##### GETBETWEEN
```
GETBETWEEN (VAR) [(STRG)] AND [(STRG)]
```
Outputs a variable to a text file

###### *example usage:*
```
STRG html = GETBETWEEN code ["<html>"] AND ["</html>"]
```
___
###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/GETBETWEEN.ls

___

###### *study the code:*
```
STRG m = "abcd1234"
STRG b = GETBETWEEN m ["b"] AND ["3"]
SHOW = b
//the output is cd12
```