# view::global
- #### Name:
    global - set global variables
- #### Synopsis:
    view::global($arguments_array)
- #### Description:
    - set global variables that applies to every render

    - ```PHP
      view::global([
        'name' => 'Eric',
        'id'   => 123
      ]);
      ```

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
    - **\<mobile\>** - **super element**, only show its content when user is using a **mobile** device
    - **\<desktop\>** - **super element**, only show its content when user is using a **desktop** computer
- #### Description:
    - make a simple multi-device webpage: 

    - ```HTML
      <mobile>
        this message will appear when user is using a phone
      </mobile>
      <desktop>
        this message will appear when user is using a computer
      </desktop>
      ```
# view::if
- #### Name:
    if - works with **super-element** \<angel if="{{arg}}"\>
- #### Synopsis:
    view::if($bool)
- #### Description:

    - ```PHP
      //in your build folder
      view::render('your_view.html',[
        'if_3_is_bigger_than_1' => angel::if(3>1)
      ]);
      ```
    - ```HTML
      <angel if="{{if_3_is_bigger_than_1}}">
        this message will appear when 3 is bigger than 1
      </angel >
      ```