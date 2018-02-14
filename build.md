- #### Name:
    - post - call a http post rule
    - get - call a http get rule
- #### Synopsis:
    - build::post($pattern, $method)
    - build::get($pattern, $method)
- #### Description:
    - build::post
        - Define a post rule:

        - ```PHP
          build::post('pattern/[a]/[b]',function($a,$b){
          //your code here
          });
          ```
        - returns: null
    - build::get
        - Define a get rule:

        - ```PHP
          build::get('pattern/[a]/[b]',function($a,$b){
          //your code here
          });
          ```
        - returns: null