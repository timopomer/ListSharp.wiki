##### GETLINE
```
GETLINE (ROWS) [(NUMB)]
```
gets single STRG from a ROWS variable at specified line

###### *example usage:*
```
STRG favLine = GETLINE PAGEROWS [42]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/GETLINE.ls

___

###### *study the code:*
```
ROWS row = {"1","2","3","4","5"}

STRG fourthline = GETLINE row [4]
SHOW = fourthline
//output is 4
```