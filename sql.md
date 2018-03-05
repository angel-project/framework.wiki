# sql::select
- #### Name:
    select - do a SELECT query
- #### Synopsis:
    sql::select($table)
- #### Description:
    - Except for select()/fetch()/count(), everything is optional.
    - ```PHP
      sql::select('table_name')
        ->where('a=? and b=?',[$a,$b])  //second parameter is optional
        ->limit([2,5])
        ->order('a_column')
        ->by('desc')
        ->fetch();  //if you only need the number of results, use count() instead
      ```
    - returns: array (single layer if there is only one result)
# sql::insert
- #### Name:
    insert - insert a query
- #### Synopsis:
    sql::insert($table)
- #### Description:
    - insert 2 arrays as seperate lines
    - ```PHP
      sql::insert('table_name')->this([$array_1, $array_2]);
      ```
    - return NULL
# sql::update
- #### Name:
    update - update a query
- #### Synopsis:
    sql::update($table)
- #### Description:
    - ```PHP
      sql::update('table_name')->this([
          'column_1'=>'value_1',
          'column_2'=>'value_2'
      ])->where('a=? and b=?',[$a,$b])->limit(3)->execute();
      ```
    - return NULL
# sql::delete
- #### Name:
    delete - delete a query
- #### Synopsis:
    sql::delete($table)
- #### Description:
    - ```PHP
      sql::delete('table_name')->where('a=? and b=?',[$a,$b])->limit(3)->execute();
      ```
    - return NULL