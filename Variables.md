## ListSharp Variables

### There are 3 types of variables in ListSharp
| Variable Name | Use                           |
|---------------|-------------------------------|
| STRG          | Store raw text                |
| ROWS          | Store multiple rows of STRG's |
| NUMB          | Store numbers                 |

There is also a temporary variable type that cannot be accessed but contains a list of NUMB's, used in foreach operations and will be officially added if there are more uses and or a special request.
### ListSharp Follows C# standards for the creation of variables
```
STRG MYSTRG = "I love"
ROWS MYLIST = {"My Listsharp",@"<here>"}
NUMB RANK = 1
```
### Yet ListSharp innovates on C# where as you dont need to declare a variable to use it
it exists the moment you try to access it


```
STRG o = o
```
all variable names exist as empty placeholders before their use

### ListSharp variables are ambiguous, they have types but easily cast into one another

```
ROWS list = {"1","2"}
STRG line = list
ROWS list = line
```
#### Additionally that means you can logically add different variable types together

```
ROWS list = {"1","2"}
ROWS list = list + "3"
STRG nums = list + 4
```
#### Sometimes you need to cast variables
```
ROWS list = STRG[{"1","2"}] + "3"
```

#### Under the hood when you assign a value to a variable type the entire value is cast to that type
```
ROWS arr = "1" + "2"
//is implicitly
ROWS arr = ROWS["1" + "2"]
//which is also implicitly
ROWS arr = ROWS["1","2"]
```

