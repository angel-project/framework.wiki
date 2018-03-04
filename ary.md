- #### Name:
    - **map** - map through an array
    - **filter** - filter through an array
    - **merge** - merge two arrays
    - **size** - get array size
    - **last** - get the last element of an array
    - **flat** - flatten a multidimensional array to singel-dimension

- #### Synopsis:
    - **ary**::map($array, function($key,$value));
    - **ary**::filter($array, function($key,$value));
    - **ary**::merge($array_1, $array_2);
    - **ary**::size($array);
    - **ary**::last($array);
    - **ary**::flat($array);
- #### Description:
    - ary::map
        - Map through an array:

        - ```PHP
           ary::map($input_array, function($key,$value){
               return $value*3;
           });
          ```
        - returns: an array with every item multiplied by 3
    - ary::filter
        - Filter through an array:
        - ```PHP
           ary::filter(input_array, function($key,$value){
             return $value>3;
           });
          ```
        - returns: an array with only items larger than 3
    - curl::post
        - Define a post rule:

        - ```PHP
          curl::post('http://www.google.com',[
              'data_a' => 'a',
              'data_b' => 'b'
          ]);
          ```
        - returns: string
    - curl::post
        - Define a post rule:

        - ```PHP
          curl::post('http://www.google.com',[
              'data_a' => 'a',
              'data_b' => 'b'
          ]);
          ```
        - returns: string
    - curl::post
        - Define a post rule:

        - ```PHP
          curl::post('http://www.google.com',[
              'data_a' => 'a',
              'data_b' => 'b'
          ]);
          ```
        - returns: string



##  ary::map(array $array, $method)  Mapping keys to values by given method   
Open file ary.php in folder ./ary <br/>   
- #### Synopsis:  
    ary::map(your_array, your_method)  

``` php
   ary::map($input_array, function($key,$value){
       return $value*3;
   }); //returns an array with every item multiplied by 3
``` 
- **Summary**: &nbsp; Function accepts an array& a method and returns an array containing mapped values.  
- **Description**: &nbsp;Function put all keys and original values into the given method and sets the return values of the  method as new values for the given array then returns the new array.<br />
- **Note**: &nbsp;Function will output an error if the user does not give a valid method.   

***

## ary::filter(array $array, $method)  Get elements that satisfy a given method from a given array.

Open file ary.php in folder ./build   
- #### Synopsis:  
    ary::filter(your_array, your_method)  

```php
ary::filter(input_array, function($key,$value){
  return $value>3;
}); //returns an array with only items larger than 3
```
- **Summary**:  Function accepts an array and a method then return an array  
- **Description**:  Function inputs all keys and values from the given array into the given method then puts all the elements make the method return true into a new array.   
- **Note**:  Function will output an error if the given method is invalid.     


***
##  ary::merge(array $array) Merge all subarrays into one array 
Open ary.php in folder ./ary  
- #### Synopsis:  
    ary::map(your_array, your_method)  

```php
ary::merge([[1,2,3],[4,5,6]]);
//returns [1,2,3,4,5,6]
```
##  ary::size(array $array) Get the size of the array  
Open ary.php in folder ./ary  
- #### Synopsis:  
    ary::size(your_array)  
```php
ary::size([1,2,3]);
//returns 3
```

## ary::last(array $array) Get the value of the last element in array  
Open ary.php in folder ./ary  
- #### Synopsis:  
    ary::last(your_array)  
```php
ary::last([1=>1,2=>2,3=>3]);
//returns 3
```  

***
## ary::flat(array $array)  Put all values in subarrays and values in the given array into one array.  
Open ary.php in folder ./ary  
- #### Synopsis:  
    ary::flat(your_array)  
```php
ary::flat([[1,2,3],[4,5,[6,7,8]]]);
//returns [1,2,3,4,5,6,7,8]
```
- **Summary**: Accepts an array and returns an array.  
- **Description**: Put all the values in the given array and the values in the subarrays together into one array. Then the function returns the new array. Subarrays will not exists in the returned array.  