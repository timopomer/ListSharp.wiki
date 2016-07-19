##### READ
```
READ[(STRG)]
```
reads location put between the 2 square brackets

###### *example usage:*
```
SRTG FileContents = READ[<here>+@"\mytextfile.txt"]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/READ.ls

___

###### *study the code:*
```
SRTG string1 = <here>
STRG string2 = @"\location\file.txt"

//i dont have to use @ to make ListSharp interpret string2 as a literal string, i can escape all backslashes like this
//by using another backslash to do it
STRG string2 = "\\location\\file.txt"

STRG fullpath = string1+string2
//fullpath is now equal to wherever your script is executed,down to the subfolder "location" and there the file "file.txt"
STRG content = READ[fullpath]

//content contains the raw data inside the file (not only textfiles can be used for this)

//you can also directly use a string as a location
STRG content = READ[<here>+@"\location\file.txt"]
```