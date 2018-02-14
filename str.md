## str::html(string $in_p)  Input a string and tranfomr it to html format  
open file str.php in folder ./str  
- #### Synopsis:  
    str::html(your_string)  
```php  
str::html('hello world'); //returns 'hello&nbsp;world'
```  
- **Description**: Function will check specific characters and change them to html characters to change the strng to html format. Then the function will return the html format string.  

***
## str::utf8(string $in_p)  change the input string to html format and return the new string  
open file str.php in folder ./str  
- #### Synopsis:  
    str::utf8(your_html_string)  
```php 
str::utf8('hello&nbsp;world'); //returns 'hello world'
```  
***

## str::cut(string $in_p, $limit)  cut the given string and return the new string containing the first $limit characters  
open file str.php in folder ./str  
- #### Synopsis:  
    str::cut(your_string,your_length)  
```php 
str::cut('hello world',7); //returns 'hello w'
```  
***  
## str::lower($input)  Change all strings in input to lower case  
open file str.php in folder ./str  
- #### Synopsis:  
    str::lower(your_string_or_your_array)  
```php  
str::lower('Hello WorlD'); //returns 'hello world'  
str::lower(['H','COM']); //returns ['h','com']
```  
- **Summary**: Function accepts a string and returns that string in lower case or accepts an array of strings and returns that array of strings in lower case.  

***  

## str::upper($input)  Change all strings in input to lower case  
open file str.php in folder ./str  
- #### Synopsis:  
    str::upper(your_string_or_your_array)  
```php  
str::upper('Hello WorlD'); //returns 'HELLO WORLD'  
str::lower(['h','com']); //returns ['H','COM']
```  
- **Summary**: Function accepts a string and returns that string in upper letters or accepts an array of strings and returns that array of strings in lower letters.  
***

## str::random($limit=10)    return a $limit length randomly made string  
open file str.php in folder ./str  
- #### Synopsis:
    str::random(your_length)
```php  
str::random(8); //generates an random str with the length of 8  
```  
- **Summary**: Function accepts a given length to make a string and returns a randomly made string.  
- **Description**: Function will randomly choose $limit numbers(The default value of limit is 10) from capital letters A-Z and lower case a-z. Then function returns string that has a length of $limit.  

***
## str::unix_dir(string $path)  Change a unix path to a windows path  
open file str.php in folder ./str  
- #### Synopsis:
    str::unix_dir(your_path)
```php  
str::unix_dir('D:\angel_home'); 
//return 'D:/angel_home'
```  
- **Summary**:  Function accepts a unix path and returns an equavalent windows path.  
- **Description**: Function seeks for specific characters in unix path and replace them with equavalent characters in windows path. Then returns the modified path.  

***