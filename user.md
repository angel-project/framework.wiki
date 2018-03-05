- #### Name:
    - **uri** - requested uri
    - **url** - requested url
    - **ip** - user's ip
    - **port** - user's port
    - **agent** - user's device agent
    - **post** - POST data
    - **get** - GET data
    - **file** - FILES upload
    - **dir** - directory of your Angel application
- #### Synopsis:
    - **user**::uri()
    - **user**::url()
    - **user**::ip()
    - **user**::port()
    - **user**::agent()
    - **user**::post($input)
    - **user**::get($input)
    - **user**::file($input)
    - **user**::dir($back)
- #### Description:
    - add_errors is for builders, others for web developers
    - ```PHP
      user::uri();
      //for http://yoururl.com/your/uri, returns: your/uri
 
      user::url();
      //for http://yoururl.com/your/uri, returns: http://yoururl.com
 
      user::ip();
      //return example: 192.168.2.2
 
      user::port();
      //return example: 4880
 
      user::agent();
      //return example: Mozilla/5.0 (iPhone; CPU iPhone OS...
 
      user::post($input);
      //you can input an array of names (returns array)
      //or a string of name (returns string)
      //to get access of specific POST data
      //
      //if $input='all', returns all POST data as an array
 
      user::get($input);
      //works the same as user::post()
 
      user::file($input);
      //works the same as user::post()
 
      user::dir($back = 0);
      //returns the directory of the location of your Angel project
      ```