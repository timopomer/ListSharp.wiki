### List of functions by type


| ROWS & STRG                                                    	|                                                             	|
|----------------------------------------------------------------	|-------------------------------------------------------------	|
| [REPLACE](https://github.com/timopomer/ListSharp/wiki/REPLACE) 	| replaces a string by another string in a rows/strg variable 	|



| STRG                                                     	|                                                  	|
|----------------------------------------------------------	|--------------------------------------------------	|
| [READ](https://github.com/timopomer/ListSharp/wiki/READ) 	| reads location put between the 2 square brackets 	|


| ROWS                                                             	|                                                                                                                   	|
|------------------------------------------------------------------	|-------------------------------------------------------------------------------------------------------------------	|
| [ROWSPLIT](https://github.com/timopomer/ListSharp/wiki/ROWSPLIT) 	| creates ROWS variable out of a string or a row by splitting it using the parameter between the 2 square brackets  	|
| [EXTRACT](https://github.com/timopomer/ListSharp/wiki/EXTRACT)   	| splits each line of a ROWS variable into multiple segments by a given parameter and extracts the collum asked for 	|
| [COMBINE](https://github.com/timopomer/ListSharp/wiki/COMBINE)   	| combines requested ROWS next to each other with a certain string in between the lines                             	|
| [GETLINES](https://github.com/timopomer/ListSharp/wiki/GETLINES) 	| takes certain rows form a ROWS variable into another ROWS variable                                                	|
| [ADD](https://github.com/timopomer/ListSharp/wiki/ADD)           	| adds ROWS/STRG variables to a single ROWS variable                                                                	|

##### COMBINE

`COMBINE[(ROWS),(ROWS),...] WITH [(STRG)]`

combines requested ROWS next to each other with a certain string in between the lines

###### *example usage:*
```
ROWS BothSides = COMBINE[RIGHTSIDE,LEFTSIDE] WITH ["<>"]
```
___

##### GETLINES

`GETLINES (ROWS) [(INT),(INT)-(INT),....]`

takes certain rows form a ROWS variable into another ROWS variable

###### *example usage:*
```
ROWS BestLines = GETLINES RIGHTSIDE [1,4-6]
```
___

##### ADD

`ADD[(VAR),(VAR),....] TO ROWS`

adds ROWS/STRG variables to a single ROWS variable

###### *example usage:*
```
ROWS AllMyCompliments = ADD["Handsome person",morecompliments] TO AllMyCompliments
```
___


#### SPECIAL functions:

##### SHOW

`SHOW = (VAR)`

Shows a variable in the output,or all the variables of a certain type by showing ALL/ROWS/STRG

###### *example usage:*
```
SHOW = ALLROWS
SHOW = "We can write what we want here"
SHOW = "ALL"
```
___

##### OUTP

`OUTP = (VAR) HERE[(STRG)]`

Outputs a variable to a text file

###### *example usage:*
```
OUTP = ALLROWS HERE[<here>+@"\output.txt"]
```
___

### Special constants

##### newline

`<newline>`

this is the newline constonant that can be used for example to split a list by each row
___
##### here

`<here>`

this is the current directory constonant that can be used for example to save a file next to the script execution
___
### Launching arguments

##### #ShowDebuggingInformation

```
#ShowDebuggingInformation: false
#ShowDebuggingInformation: true
```

Enables or disables the showing of debugging information in the output of the console like the interperted c# code