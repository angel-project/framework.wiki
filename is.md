## is::mobile()   Check the user's agent is a computer or a mobile phone.  
open file is.php in folder ./is  
- #### Synopsis:  
    is::mobile()  
```php  
is::mobile()
//true if user is using a phone
```
- **Description**: Function transform the user's agent string into lower letters then check if it contains 'mobile', 'android', or 'phone' to determine what agent the user is using.   

***  

## is::empty($in_p=null) Check if anything is empty  
open is.php in folder ./is  
- #### Synopsis:  
    is::empty(your_array_file_or_str) 
```php
is::empty($array_file_or_str)
//true if []/['','']/''/0 or $_FILES['a_file'] does not exists
```

- **Summary**: Function accepts an array or a string and returns a boolean.  
- **Description**: If the user inputs an array, function will check if $_FILES is empty, if array as whole is empty, and if any array item is empty. If the user inputs a string, function will check if the string is an empty string.  
- **Note**: Function returns false if $in_p is not an array or a string.   

***
## is::ary($input)  Judge if the input is an array  
Open is.php in folder ./is  
- #### Synopsis:  
    is::ary(your_array) 
```php
is::ary($array);
//true if $array is an array
```  

***
## is::str($input)  Judge if the input is a string  
Open is.php in folder ./is  
```php
is::str($str);
//true if $str is a string
``` 

***
## is::int($input)  Judge if the input is an integer
Open is.php in folder ./is  
```php
is::int($int);
//true if $int is an integer
```  
***
## is::float($input)  Judge if the input is a float
Open is.php in folder ./is  
```php
is::float($float);
//true if $float is a float
```   

***
## regex($input) check if the input matches a regular expression  
opens is.php in folder ./is  
```php  
is::regex($input);  
//true if $input is a regular expression
```

- **Summary**:  Function returns true if the input matches a regular expression and returns false if the input does not match a regular expression  

***
## is::in($part, $full)  Check if $part is a part of $full  
open file is.php in folder ./is  
- #### Synopsis:  
    is::in(your_part,your_full) 
```php
is::in($part,$full); 
//true if $part is a part of $full
```  
- **Summary**: Function accepts two parameters and returns true if the first parameter is a part of the second parameter.  
- **Description**: If $full is an array, function will loops over $full and check if $part is a part of a value in the array.  If $full is not an array and $part is a regular expression, function will check if $part and $full perform a regular expresssion match. If $full is not an array and $part is not a regular expression, function will assume they are strings and check if $part is a substring of $full.  

***

## is::url(string $url)  check if any url is in the input string and return the url if ther are any. 
open file is.php in folder ./is  
```php 
is::url(string $url)
//return the url if true and false if there's no valid url.
```

***
## is::dir(string $url)  check if the input string has an directory and return the directory if there are any.
open file is.php in folder ./is  
```php 
is::dir(string $dir)
//true if any directory is contained in $dir
```

***

## is::email(string $email)  check if the input string has an email and return the email if there are any.
open file is.php in folder ./is  
```php 
is::email(string $email)
//return the email address if true and return false if there's no valid email address.
```