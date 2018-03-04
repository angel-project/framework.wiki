- #### Name:
    - post - call a http post rule
    - get - call a http get rule
- #### Synopsis:
    - curl::post($url, $data)
    - curl::get($url)
- #### Description:
    - curl::post
        - Define a post rule:

        - ```PHP
          curl::post('http://www.google.com',[
              'data_a' => 'a',
              'data_b' => 'b',
              'data_c' => 'file@dir/to/file'  //upload a local file
          ]);
          ```
        - returns: string
    - curl::get
        - Define a get rule:

        - ```PHP
          curl::get('http://www.google.com');
          ```
        - returns: string