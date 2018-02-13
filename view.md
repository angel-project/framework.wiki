# view::render
```
public static function render(string $file, array $input)
{
    ob_start();
    require user::dir().'/view/'.$file;
    $out = ob_get_contents();
    ob_end_clean();
    $out = self::mobile($out);
    $out = self::mustache($out,$input);
    $out = self::angel_if($out,$input);
    return $out;
}
```
- #### Name:
    render - render a view
- #### Synopsis:
    view::render(your_file, arguments_array)
- #### Description:
    - render a view with a set of arguments

    - ```
      view::render('your_view.html',[
      'a_argument' => 'value_1',
      'b_argument' => 'value_2'
      ]);
      ```
    - typically the file is html format, but other formats such as txt would be fine
    - the directory of the file is build_path/view/
# view::style
```
public static function style(array $input)
{
    $out = '';
    foreach ($input as $value)
    {
        if(is::url($value) or is::dir($value))
        {
            $out .= '<link rel="stylesheet" href="'.$value.'" />';
        }
    }
    return $out;
}
```
- #### Name:
    style - specify the style of the page
- #### Synopsis:
    view::style($input_array)
- #### Description:
    - set the page style, typically in css format

    - ```
      view::style([
      //your style files
      ]);
      ```
# view::script
```
public static function script(array $input)
{
    $out = '';
    foreach ($input as $value)
    {
        if(is::url($value) or is::dir($value))
        {
            $out .= '<script src="'.$value.'" type="text/javascript"></script>';
        }
    }
    return $out;
}
```
- #### Name:
    script - specify the script of the page
- #### Synopsis:
    view::script($script_array)
- #### Description:
    - set the page script, typically in JavaScript format

    - ```
      view::script([
      //your script files
      ]);
      ```
# view::mobile
```
private static function mobile(string $out)
{
    if(is::mobile())
    {
        $out = str_replace(['<mobile>','</mobile>'],'',preg_replace('/(<desktop>)[\s\S]*(<\/desktop>)/u','',$out));
    }
    else
    {
        $out = str_replace(['<desktop>','</desktop>'],'',preg_replace('/(<mobile>)[\s\S]*(<\/mobile>)/u','',$out));
    }
    return $out;
}
```
- #### Name:
    mobile - adjust the page by the device
- #### Synopsis:
    view::mobile($string)
- #### Description:
    - change the string to adjust for the desktop and mobile platform

    - ```
      view::mobile($string);
      ```
    - returns the adjusted string
# view::mustache
```
private static function mustache(string $out,array $input)
{
    foreach ($input as $key=>$value)
    {
        $out = str::replace(sprintf('{{{'.$key.'}}}'),$value,$out);
    }
    return $out;
}
```
- #### Name:
    mustache - support for the mustache
- #### Synopsis:
    view::mustache($output_string, $input_array)
- #### Description:
    - mustache support

    - ```
      view::mustache(string, [
      //your input
      ])
      ```
    - 
# view::angel_if
```
private static function angel_if(string $out)
{
      return str_replace(['<angel if="yes_if">','<angel if=\'yes_if\'>','</angel>'],'',preg_replace('/((<angel if="no_if">)|(<angel if=\'no_if\'>))[\s\S]*(<\/angel>)/u','',$out));
}
```
- #### Name:
    angel_if - an enhanced boolean judge
- #### Synopsis:
    view::angel_if($string)
- #### Description:

    - ```
      view::angel_if($string);
      ```
# view::if
```
public static function if($in)
{
    if($in)
    {
        return 'yes_if';
    }
    else
    {
        return 'no_if';
    }
}
```
- #### Name:
    if - boolean judgement of the parameter
- #### Synopsis:
    view::if($bool)
- #### Description:

    - ```
      view::if($input);
      ```
    - returns 'yes_if' if true, 'no_if' otherwise