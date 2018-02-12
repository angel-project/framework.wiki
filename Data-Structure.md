##  ary::map(array $array, $method)  Mapping keys to values by given method   
Open file ary.php in folder ./ary <br/>

``` php
    public static function map(array $array, $method) {
      if(gettype($method)==='object'){
        foreach($array as $key=>$value) {
          $array[$key] = call_user_func_array($method,[$key,$value]);
        }
        return $array;
      }else{
        system::add_error('ary::map()','missing_function','second parameter must be a function object');
      }
    }
``` 
**Summary**: &nbsp; Function accepts an array& a method and returns an array containing mapped values.  
**Description**: &nbsp;Function put all keys and original values into the given method and sets the return values of the method as new values for the given array then returns the new array.<br />
**Note**: &nbsp;Function will output an error if the user does not give a valid method.   

***

## ary::filter(array $array, $method)  Get elements that satisfy a given method from a given array.

***
Open file ary.php in folder ./build 
```php
public static function filter(array $array, $method) {
      if(gettype($method)==='object'){
        $out = [];
        foreach ($array as $key=>$value) {
          if(call_user_func_array($method,[$key,$value])){
            $out[$key] = $value;
          }
        }
        return $out;
      }else{
        system::add_error('ary::filter()','missing_function','second parameter must be a function object');
      }
    }
```
**Summary**:  Function accepts an array and a method then return an array  
**Description**:  Function inputs all keys and values from the given array into the given method then puts all the elements make the method return true into a new array.   
**Note**:  Function will output an error if the given method is invalid.     


***
##  ary::merge(array $array) Merge all subarrays into one array 
Open ary.php in folder ./ary  
```php
public static function merge(array $array) {
      return call_user_func_array('array_merge',$array);
    }
```
##  ary::size(array $array) Get the size of the array  
Open ary.php in folder ./ary  
```php
public static function size(array $array) {
      return sizeof($array);
    }
```

## ary::last(array $array) Get the value of the last element in array  
Open ary.php in folder ./ary  
```php
public static function last(array $array) {
        return array_values(array_slice($array, -1))[0];
    }
```  

***
## ary::flat(array $array)  Put all values in subarrays and values in the given array into one array.

***  
Open ary.php in folder ./ary  
```php
public static function flat(array $array) {
      $out = [];
      foreach($array as $key=>$value) {
        if(is_array($value)){
          $out = array_merge($out,self::flat($value));
        }else{
          $out[] = $value;
        }
      }
      return $out;
    }
```
**Summary**: Accepts an array and returns an array.  
**Description**: Put all the values in the given array and the values in the subarrays together into one array. Then the function returns the new array. Subarrays will not exists in the returned array.  


***  
## is::mobile()   Check the user's agent is a computer or a mobile phone.  

***
open file is.php in folder ./is  
```php  
public static function mobile() {
      $agent = strtolower(user::agent());
      return strpos($agent, 'mobile') || strpos($agent, 'android') || strpos($agent, 'iphone');
    }
```
**Description**: Function transform the user's agent string into lower letters then check if it contains 'mobile', 'android', or 'phone' to determine what agent the user is using.   

***  

## is::empty($in_p=null) Check if anything is empty  

***

open is.php in folder ./is  
```php
public static function empty($in_p=null) {
      $flag = false;
      if(is::ary($in_p)){
        if(array_key_exists('error',$in_p)){
          if($in_p['error'] === UPLOAD_ERR_NO_FILE){
            $flag = true;
          } //if $_FILES is empty
        }elseif(empty($in_p)){
          $flag = true; //if array as whole is empty
        }else{
          foreach ($in_p as $value) {
            if(empty($value)){
              $flag = true;
            }
          } //if array item is empty
        }
      }else{
        if(empty($in_p)){
          $flag = true;
        } //if str is empty
      }
      return $flag;
    }
```

**Summary**: Function accepts an array or a string and returns a boolean.  
**Description**: If the user inputs an array, function will check if $_FILES is empty, if array as whole is empty, and if any array item is empty. If the user inputs a string, function will check if the string is an empty string.  
**Note**: Function returns false if $in_p is not an array or a string.   

***
## is::ary($input)  Judge if the input is an array  
Open is.php in folder ./is  
```php
public static function ary($input) {
      return is_array($input);
    }
```  

***
## is::str($input)  Judge if the input is a string  
Open is.php in folder ./is  
```php
public static function str($input) {
      return gettype($input)==='string'?true:false;
    }
```  

***
## is::int($input)  Judge if the input is an integer
Open is.php in folder ./is  
```php
public static function int($input) {
      return gettype($input)==='integer'?true:false;
    }
```  
***
## is::float($input)  Judge if the input is a float
Open is.php in folder ./is  
```php
public static function float($input) {
      return is_float($input);
    }

```   

***
## regex($input) check if the input matches a regular expression  

***

opens is.php in folder ./is  
```php  
public static function regex($input) {
      return @preg_match($input,'')!==false?true:false;
    }
```

**Summary**:  Function returns true if the input matches a regular expression and returns false if the input does not match a regular expression  

***
## is::in($part, $full)  Check if $part is a part of $full  

***
open file is.php in folder ./is  
```php
public static function in($part,$full) {
      $flag = false;
      if(is::ary($full)){
        foreach ($full as $key=>$value) {
          if(is::regex($part)){
            if(preg_match($part,$value)){
              $flag = true;
            }
          }else{
            if(!(strpos($value,$part)===false)){
              $flag = true;
            }
          }
        }
      }else{
        if(is::regex($part)){
          if(preg_match($part,$full)){
            $flag = true;
          }
        }else{
          if(strpos($full,$part)!=false){
            $flag = true;
          }
        }
      }
      return $flag;
    }
```  
**Summary**: Function accepts two parameters and returns true if the first parameter is a part of the second parameter.  
**Description**: If $full is an array, function will loops over $full and check if $part is a part of a value in the array.  If $full is not an array and $part is a regular expression, function will check if $part and $full perform a regular expresssion match. If $full is not an array and $part is not a regular expression, function will assume they are strings and check if $part is a substring of $full.  

***

## is::url(string $url)  check if any url is in the input string and return the url if ther are any. 

open file is.php in folder ./is  
```php 
public static function url(string $url){
      return filter_var($url, FILTER_VALIDATE_URL);
    }
```

***
## is::dir(string $url)  check if the input string has an directory and return the directory if there are any.

open file is.php in folder ./is  
```php 
public static function dir(string $dir){
      return file_exists($dir);
    }
```

***

## is::email(string $email)  check if the input string has an email and return the email if there are any.
open file is.php in folder ./is  
```php 
public static function email(string $email){
      return filter_var($email, FILTER_VALIDATE_EMAIL);
    }
```

***   
## str::html(string $in_p)  Input a string and tranfomr it to html format  

***
open file str.php in folder ./str  
```php  
public static function html(string $in_p) {
      $pro=htmlspecialchars($in_p);
      $pro=preg_replace("/(\\r)+(\\n)+/","<br>",$pro);
      $pro=preg_replace("/(<br>){2,}/","<br><br>",$pro);
      $pro=str_replace(" ","&nbsp;",$pro);
      return preg_replace("/(&nbsp;){2,}/","&nbsp;&nbsp;",$pro);
    }
```  
**Description**: Function will check specific characters and change them to html characters to change the strng to html format. Then the function will return the html format string.  

***
## str::utf8(string $in_p)  change the input string to html format and return the new string  

***
open file str.php in folder ./str  
```php 
public static function utf8(string $in_p) {
      $value = str_replace("<br>","\n",$in_p);
      return str_replace("&nbsp;"," ",$in_p);
    }
```  
***

## str::cut(string $in_p, $limit)  cut the given string and return the new string containing the first $limit characters  

***
open file str.php in folder ./str  
```php 
public static function cut(string $in_p,$limit) {
      return mb_substr($in_p,0,$limit,'UTF-8');
    }
```  
***  
## str::lower($input)  Change all strings in input to lower case  

open file str.php in folder ./str  
```php  
public static function lower($input) {
      if(is::ary($input)){
        return ary::map($input,function($key,$value){
          return strtolower($value);
        });
      }else{
        return strtolower($input);
      }
    }
```  
**Summary**: Function accepts a string and returns that string in lower case or accepts an array of strings and returns that array of strings in lower case.  

***
## str::upper($input)  Change all strings in input to lower case  

open file str.php in folder ./str  
```php  
public static function upper($input) {
      if(is::ary($input)){
        return ary::map($input,function($key,$value){
          return strtoupper($value);
        });
      }else{
        return strtoupper($input);
      }
    }
```  
**Summary**: Function accepts a string and returns that string in upper letters or accepts an array of strings and returns that array of strings in lower letters.  

***
## str::random($limit=10)    return a $limit length randomly made string  

***
open file str.php in folder ./str  
```php  
public static function random($limit=10) {
      $characters = 'ABCDEFGHIJKLMNOPQRSTUVWXYMZabcdefghijklmnopqrstuvwxyz';
      $string='';
      $max=strlen($characters)-1;
      for($i=0;$i<$limit;$i++){
        $string.=$characters[mt_rand(0,$max)];
      }
      return $string;
    }
```  
**Summary**: Function accepts a given length to make a string and returns a randomly made string.  
**Description**: Function will randomly choose $limit numbers(The default value of limit is 10) from capital letters A-Z and lower case a-z. Then function returns string that has a length of $limit.  

***
## str::unix_dir(string $path)  Change a unix path to a windows path  

***
open file str.php in folder ./str  
```php  
public static function unix_dir(string $path){
      $path = str_replace( '\\', '/', $path );
      $path = preg_replace( '|(?<=.)/+|', '/', $path );
      if ( ':' === substr( $path, 1, 1 ) ) {
          $path = ucfirst( $path );
      }
      return $path;
    }
```  
**Summary**:  Function accepts a unix path and returns an equavalent windows path.  
**Description**: Function seeks for specific characters in unix path and replace them with equavalent characters in windows path. Then returns the modified path.  

***






   