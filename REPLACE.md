##### REPLACE
```
REPLACE[(STRG),(STRG)] IN (VAR)
```
repalces a certain string by another string in a rows/strg variable

###### *example usage:*
```
SRTG Mylang = REPLACE["python","ListSharp"] IN somestrg
ROWS Mylangs = REPLACE["python","ListSharp"] IN somerows
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/REPLACE.ls

___

###### *study the code:*
```
SRTG string1 = "123a56"
SRTG string1 = REPLACE["a","4"] IN string1

//string1 is now equal to 123456

ROWS rows1 = {"123456","friend"}
ROWS rows1 = REPLACE["string1","hello"] IN rows1

//replacing also works with STRG variables as parameters
//rows1 is now equal to {"hello","friend"}
```