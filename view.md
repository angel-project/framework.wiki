# view::render
- #### Name:
    render - render a view
- #### Synopsis:
    view::render($your_template_file, $arguments_array)
- #### Description:
    - render a view with a template and a set of arguments

    - ```PHP
      //in your build folder
      view::render('your_view.html',[
        'a_argument' => 'value_1',
        'b_argument' => 'value_2'
      ]);
      ```
    - typically the  file is in html format, but other formats such as txt works fine
    - the directory of the file is under **build_path/view**
    - view::render() uses **mustache** to fill you template, variables are wrapped with **{{this}}**:
    - ```HTML
      <!--in your view folder-->
      <html>
        <h1>{{a_argument}}</h1>
        <h2>{{b_argument}}</h2>
      </html>
      ```

# view::style/script
- #### Name:
    style - include CSS/js files in your templet
- #### Synopsis:
    - view::style($input_array)
    - view::script($input_array)
- #### Description:
    - ```PHP
      //in your build folder
      view::render('your_view.html',[
        'style' => view::style([
          user::url().'/view/file/style/1.css',
          user::url().'/view/file/style/2.css',
          user::url().'/view/file/style/3.css'
        ]),
        'script' => view::style([
          user::url().'/view/file/script/1.js',
          user::url().'/view/file/script/2.js',
          user::url().'/view/file/script/3.js'
        ])
      ]);
      ```
    - ```HTML
      <!--in your view folder-->
      <html>
        {{style}}
        {{script}}
      </html>
      ```
    - ```HTML
      <!--output-->
      <html>
        <link rel="stylesheet" href="https://yoururl.com/view/file/style/1.css">
        <link rel="stylesheet" href="https://yoururl.com/view/file/style/2.css">
        <link rel="stylesheet" href="https://yoururl.com/view/file/style/3.css">
        <script src="https://yoururl.com/view/file/script/1.js" type="text/javascript"></script>
        <script src="https://yoururl.com/view/file/script/2.js" type="text/javascript"></script>
        <script src="https://yoururl.com/view/file/script/3.js" type="text/javascript"></script>
      </html>
      ```

# \<mobile\> and \<desktop\>
- #### Name:
    - \<mobile\> - super element, only show its content when user is using a **mobile** device
    - \<desktop\> - super element, only show its content when user is using a **desktop** computer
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