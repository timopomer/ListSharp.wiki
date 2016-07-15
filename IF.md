##### IF
```
[IF (STRG) (IS|ISNOT|CONTAINS|CONTAINSNOT) (STRG)]
[IF (ROWS) (IS|ISNOT|CONTAINS|CONTAINSNOT) (ROWS)]
[IF (ROWS) (CONTAINS|CONTAINSNOT) (STRG)]
[IF (STRG|ROWS) LENGTH (ISEQUAL|ISOVER|ISUNDER) (STRG|ROWS) LENGTH]
[IF NUMB (ISEQUAL|ISOVER|ISUNDER) NUMB]
```

Checks condition and performs next line depending on whether it evaluates to be true or false

###### *example usage:*
```
[IF list LENGTH ISEQUAL 6]
{
SHOW=list
}
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/IF.ls

___


###### *study the code:*
```
ROWS chars = {"a","b","c","d","e","g"}
[IF chars CONTAINS "c"]
SHOW="it contains c"

```