##### NOTF
```
NOTF = (STRG)
```
Displays a notification to the user to let him know something is happening before he can see the output at the end

###### *example usage:*
```
NOTF = "almost done!"
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/NOTF.ls

___

###### *study the code:*
```
[FOREACH NUMB IN 1 TO 10000000 AS index]
[IF index ISEQUAL 5000000]
NOTF = "got to 5m"

//this shows a notification midway iterating to one million
```