##### FOREACH

`FOREACH STRG IN (ROWS) AS (STRG_TEMP)`

splits each line of a ROWS variable into a Temporary STRG variable so you can do something for each line

###### *example usage:*
```
[FOREACH STRG IN allPeople AS person]
{
SHOW=person
}
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/FOREACH.ls

___

___

###### *study the code:*
```
ROWS chars = {"a","b","c","d","e","g"}
[FOREACH STRG IN chars AS character]
{
//shows a then b then c ....
SHOW=character
}
```