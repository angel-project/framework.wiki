# jump::back
```PHP
public static function back($back=-1)
{
    if($back<0)
    {
        echo "<script>history.go(".$back.");</script>";
    }
    else
    {
        system::add_error('jump::back()','not_negative','only accepts negative input');
    }
}
```
- #### Name:
    back - jump back to a previous page
- #### Synopsis:
    jump::back($negative_number)
- #### Description:
    - redirect to history visits (input data saved)

    - ```PHP
      jump::back(-n);  // -n is a negative integer
      ```
    - change to the n-th last history page
    - takes negative parameters, otherwise sends an error message
# jump::to
```
public static function to($url)
{
    header('Location:'.$url);
}
```
- #### Name:
    to - jump to a new page with specified url
- #### Synopsis:
    jump::to($url)
- #### Description:
    - redirect to an url

    - ```
      jump::to('https://www.google.com');
      ```
    - change to google.com
# jump::refresh
```
public static function refresh()
{
    header("Refresh:0");
}
```
- #### Name:
    refresh - refresh the current page
- #### Synopsis:
    jump::refresh()
- #### Description:
    - refresh the current page

    - ```
      jump::refresh();
      ```
    - takes no parameter