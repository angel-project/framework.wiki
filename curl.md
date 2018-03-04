- #### Name:
    - **post** - remotely request a server using **POST** request
    - **get** - remotely request a server using **GET** request
- #### Synopsis:
    - **curl**::post($url, $data)
    - **curl**::get($url)
- #### Description:
    - curl::post
        - Define a post request:

        - ```PHP
          curl::post('http://www.google.com',[
              'data_a' => 'a',
              'data_b' => 'file@dir/to/file'  //upload a local file
          ]);
          ```
        - returns: string
    - curl::get
        - Define a get request:

        - ```PHP
          curl::get('http://www.google.com');
          ```
        - returns: string