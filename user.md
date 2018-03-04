- #### Name:
    - uri - get user's request uri
    - url - get user's request url
    - ip - get user's ip
    - port - get user's port
    - agent - get user's agent
    - post - get user's POST data
    - get - get user's GET data
    - file - get user's FILES upload
    - dir - get directory of your Angel application
- #### Synopsis:
    - user::uri()
    - user::url()
    - user::ip()
    - user::port()
    - user::agent()
    - user::post($input)
    - user::get($input)
    - user::file($input)
    - user::dir($back)
- #### Description:
    - add_errors is for builders, others for web developers
    - ```PHP
      user::uri();
      ```
    - ```PHP
      user::url();
      ```
    - ```PHP
      user::ip();
      ```
    - ```PHP
      user::port();
      ```
    - ```PHP
      user::agent();
      ```
    - ```PHP
      user::post($input);
      ```
    - ```PHP
      user::get($input);
      ```
    - ```PHP
      user::file($input);
      ```
    - ```PHP
      user::dir($back = 0);
      ```