# view::render
- #### Name:
    render - render a view
- #### Synopsis:
    view::render(your_file, arguments_array)
- #### Description:
    - render a view with a set of arguments

    - ```PHP
      view::render('your_view.html',[
      'a_argument' => 'value_1',
      'b_argument' => 'value_2'
      ]);
      ```
    - typically the file is html format, but other formats such as txt would be fine
    - the directory of the file is build_path/view/
# view::style
- #### Name:
    style - specify the style of the page
- #### Synopsis:
    view::style($input_array)
- #### Description:
    - set the page style, typically in css format

    - ```PHP
      view::style([
      //your style files
      ]);
      ```
# view::script
- #### Name:
    script - specify the script of the page
- #### Synopsis:
    view::script($script_array)
- #### Description:
    - set the page script, typically in JavaScript format

    - ```PHP
      view::script([
      //your script files
      ]);
      ```
# view::mobile
- #### Name:
    mobile - adjust the page by the device
- #### Synopsis:
    view::mobile($string)
- #### Description:
    - change the string to adjust for the desktop and mobile platform

    - ```PHP
      view::mobile($string);
      ```
    - returns the adjusted string
# view::mustache
- #### Name:
    mustache - support for the mustache
- #### Synopsis:
    view::mustache($output_string, $input_array)
- #### Description:
    - mustache support

    - ```PHP
      view::mustache(string, [
      //your input
      ])
      ```
    - 
# view::angel_if
- #### Name:
    angel_if - an enhanced boolean judge
- #### Synopsis:
    view::angel_if($string)
- #### Description:

    - ```PHP
      view::angel_if($string);
      ```
# view::if
- #### Name:
    if - boolean judgement of the parameter
- #### Synopsis:
    view::if($bool)
- #### Description:

    - ```PHP
      view::if($input);
      ```
    - returns 'yes_if' if true, 'no_if' otherwise