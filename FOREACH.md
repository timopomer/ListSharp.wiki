##### FOREACH
```
[FOREACH STRG IN (ROWS) AS (STRG_TEMP)]
[FOREACH NUMB IN (NUMB),(NUMB) TO (NUMB),.... AS (NUMB_TEMP)]
```
Iterates over a ROWS or NUMB list to let you do an action on each one of them        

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

