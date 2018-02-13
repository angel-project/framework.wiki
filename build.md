# build::post
```
public static function post($pattern, $method)
{
    $list =& self::$post_methods;
    if(!array_key_exists($pattern, $list))
    {
        $list[$pattern] = $method;
    }
    else
    {
        system::add_error('build::post()','conflict','method name '.$pattern.' in conflict');
    }
}
```
- #### Name:
    post - call a http post rule
- #### Synopsis:
    build::post($pattern, $method)
- #### Description:
    - Define a post rule:

    - ```
      build::post('pattern/[a]/[b]',function($a,$b){
      //your code here
      });
      ```
    - returns: null
# build::get
```
public static function get($pattern, $method)
{
    $list =& self::$get_methods;
    if(!array_key_exists($pattern, $list))
    {
        $list[$pattern] = $method;
    }
    else
    {
        system::add_error('build::get()','conflict','method name '.$pattern.' in conflict');
    }
}
```
- #### Name:
    get - call a http get rule
- #### Synopsis:
    build::get($pattern, $method)
- #### Description:
    - Define a get rule:

    - ```
      build::get('pattern/[a]/[b]',function($a,$b){
      //your code here
      });
      ```
    - returns: null