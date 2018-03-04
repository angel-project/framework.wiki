# str::html    
- #### Name:
    html - Input a string and tranfomr it to html format  
- #### Synopsis:  
    str::html($your_string)  
- #### Description:
    - Function will check specific characters and change them to html characters to change the strng to html format. Then the function will return the html format string 
    - ```php  
      str::html('hello world'); //returns 'hello&nbsp;world'
      ```  
## str::utf8 
- #### Name:
    utf8 - change the input string to html format and return the new string 
- #### Synopsis:  
    str::utf8($your_html_string)  
- #### Description:
    ```php 
    str::utf8('hello&nbsp;world'); //returns 'hello world'
    ```  
## str::cut
- #### Name:
    cut - cut the given string and return the new string containing the first $limit characters  
- #### Synopsis:  
    str::cut($your_string, $your_length)  
- #### Description:
    - ```php 
      str::cut('hello world',7); //returns 'hello w'
      ```    
## str::lower  
- #### Name:
    lower - Change all strings in input to lower case
- #### Synopsis:  
    str::lower($your_string_or_your_array)  
- #### Description:
    - Function accepts a string and returns that string in lower case or accepts an array of strings and returns that array of strings in lower case
    - ```php  
      str::lower('Hello WorlD'); //returns 'hello world'  
      str::lower(['H','COM']); //returns ['h','com']
      ``` 
## str::upper
- #### Name:
    upper - Change all strings in input to lower case  
- #### Synopsis:  
    str::upper($your_string_or_your_array)  
- #### Description:
    - Function accepts a string and returns that string in upper letters or accepts an array of strings and returns that array of strings in lower letters
    - ```php  
      str::upper('Hello WorlD'); //returns 'HELLO WORLD'  
      str::upper(['h','com']); //returns ['H','COM']
      ```  
## str::random      
- #### Name:
    random - return a $limit length randomly made string
- #### Synopsis:
    str::random($your_length)
- #### Description:
    - Function accepts a given length to make a string and returns a randomly made string
    - Function will randomly choose $limit numbers(The default value of limit is 10) from capital letters A-Z and lower case a-z. Then function returns string that has a length of $limit
    - ```php  
      str::random(8); //generates an random str with the length of 8  
      ```  
## str::unix_dir   
- #### Name: 
    unix_dir - Change a windows path to a unix path
- #### Synopsis:
    str::unix_dir($your_path)
- #### Description:
    - Function accepts a windows path and returns an equivalent unix path
    - Function seeks for specific characters in windows path and replace them with equavalent characters in unix path. Then returns the modified path 
    - ```php  
      str::unix_dir('D:\angel_home'); 
      //return 'D:/angel_home'
      ```   
## str::windows_dir
- #### Name:
    windows_dir - Change a unix path to a windows path
- #### Synopsis:
    str::windows_dir($your_path)
- #### Description:
    - Function accepts a unix path and returns an equivalent windows path
    - Function seeks for specific characters in windows path and replace them with equavalent characters in unix path. Then returns the modified path
    - ```php
      str::windows_dir('D:/path');
      //return 'C:\path'
      ```