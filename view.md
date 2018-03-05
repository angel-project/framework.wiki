# view::render
- #### Name:
    render - render a view
- #### Synopsis:
    view::render($your_template_file, $arguments_array)
- #### Description:
    - render a view with a template and a set of arguments

    - ```PHP
      view::render('your_view.html',[
        'a_argument' => 'value_1',
        'b_argument' => 'value_2'
      ]);
      ```
    - typically the  file is in html format, but other formats such as txt works fine
    - the directory of the file is under **build_path/view**
    - view::render() uses **mustache** to fill you template, variables are wrapped with **{{this}}**:
    - ```HTML
      <html>
        <h1>{{a_argument}}</h1>
        <h2>{{b_argument}}</h2>
      </html>
      ```

# view::style
- #### Name:
    style - include CSS files in your templet
- #### Synopsis:
    view::style($input_array)
- #### Description:
    - ```PHP
      view::render('your_view.html',[
        'style' => view::style([
          user::dir().'/view/file/style/1.css',
          user::dir().'/view/file/style/2.css',
          user::dir().'/view/file/style/3.css'
        ]),
      ]);
      ```
    - ```HTML
      <html>
        {{style}}
      </html>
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