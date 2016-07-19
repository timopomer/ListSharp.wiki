##### OUTP
```
OUTP = (VAR) HERE[(STRG)]
```
Outputs a variable to a text file

###### *example usage:*
```
OUTP = ALLROWS HERE[<here>+@"\output.txt"]
```
___
###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/OUTP.ls

___

###### *study the code:*
```
ROWS a = {"1","2","3"}
STRG b = "abc"
OUTP = a HERE[<here>+@"\numbers.txt"]
OUTP = b HERE[<here>+@"\characters.txt"]
```