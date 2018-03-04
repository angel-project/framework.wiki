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
 
      user::url();
 
      user::ip();
 
      user::port();
 
      user::agent();
 
      user::post($input);
 
      user::get($input);
 
      user::file($input);
 
      user::dir($back = 0);
      ```