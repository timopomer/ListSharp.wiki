## ListSharp Variables

### There are 3 types of variables in ListSharp
| Variable Name | Use                           |
|---------------|-------------------------------|
| STRG          | Store raw text                |
| ROWS          | Store multiple rows of STRG's |
| NUMB          | Store numbers                 |

There is also a temporary variable type that cannot be accessed but contains a list of NUMB's, used in foreach operations and will be officially added if there are more uses and or a special request.
### ListSharp Follows c# standards for the creation of variables
```
STRG MYSTRG = "I love"
ROWS MYLIST = {"My Listsharp",@"<here>"}
NUMB RANK = 1
```
### Yet ListSharp innovates on c# where as you dont need to declare a variable to use it
it exists the moment you try to access it

for example
```
ROWS c = ADD["a","b"] TO c
```
c exists when you try to add 2 STRG's to it, even tho its declaration should in theory only happen after you did that -> all variable names exist as empty placeholders before their use

