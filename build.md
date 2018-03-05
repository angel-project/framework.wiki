- #### Name:
    - **post** - set up a router that response to POST requests
    - **get** - set up a router that response to GET requests
- #### Synopsis:
    - **build**::post($pattern, $method)
    - **build**::get($pattern, $method)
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