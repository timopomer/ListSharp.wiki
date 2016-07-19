##### ROWSPLIT
```
ROWSPLIT (VAR) BY [(VAR)]
```
creates ROWS variable out of a string or a row by splitting it using the parameter between the 2 square brackets

###### *example usage:*
```
ROWS AllLines = ROWSPLIT FileContents BY [<newline>]
ROWS DotSplit = ROWSPLIT AllLines BY ["."]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/ROWSPLIT.ls
___

###### *study the code:*
```
STRG combinedstuff = "a:b:c:d"
ROWS letters = ROWSPLIT combinedstuff BY [":"]

//letters will now be a list where each line contains a single letter -> line 1 is "a", line 2 is "b" etc etc
```