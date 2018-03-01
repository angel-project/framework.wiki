- #### Name:
    - get_runtime - detect the runtime
    - get_error - detect the error
    - autoload - automatically load php files given a path
    - add_errors - add error messages
- #### Synopsis:
    - system::get_runtime($switch)
    - system::get_error($switch)
    - system::autoload($path)
    - system::add_error($method, $code, $error)
- #### Description:
    - add_errors is for builders, others for web developers
    - ```PHP
      system::get_runtime('on');
      ```
    - ```PHP
      system::get_error('on');
      ```
    - ```PHP
      system::autoload($local_path);
      ```
    - ```PHP
      system::add_error($method_name,$error);
      ```