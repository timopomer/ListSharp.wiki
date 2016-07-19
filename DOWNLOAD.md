##### DOWNLOAD
```
DOWNLOAD[(STRG)]
```
downloads html code from website url that is put between the 2 square brackets

###### *example usage:*
```
STRG sitecontent = DOWNLOAD[@"http://google.com"]
```
___

###### *test case:*
download now: https://github.com/timopomer/ListSharp/blob/master/ListSharp/Examples/DOWNLOAD.ls

___

###### *study the code:*
```
STRG url = @"http://github.com"
//the url can be stored in a STRG
STRG html = DOWNLOAD[url]
//now that the full html is stored in a STRG we can apply other functions on it to split it by <newline> etc
```