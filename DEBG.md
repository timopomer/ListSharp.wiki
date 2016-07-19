##### DEBG
```
DEBG = (STRG|ROWS|NUMB)
```
Shows variable to user in a window that lets him copy it and use it for debugging purpuses

###### *example usage:*
```
DEBG = "This line might be faulty"
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/DEBG.ls

___

###### *study the code:*
```
ROWS nums = {"1","2","3","4","5","6","7","8","9"}
[IF nums CONTAINS "1"]
DEBG = nums

//this might indicate a bug so I indicate a DEBG to hypothetically see whats wrong with nums
```