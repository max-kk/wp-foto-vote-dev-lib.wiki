## Working with plugin Database

Plugin use custom tables for save all common data types: contests, competitors, meta, votes, forms, subscribers.
Primary reason - to make plugin faster and data structure easier (withtout using a lot meta fields).
Of course this imposes some limits (unlike using register_post_type & wp_posts table), but I think you will be happy to work with it.

### ORM

Plugin have simple inbuild ORM that allows easily getting data from database.
Each data type has his own model: 
* contests: **ModelContest**
* competitors: **ModelCompetitors**
* meta: **ModelMeta**
* votes: **ModelVotes**
* forms: **ModelForms**
* subscribers: **ModelSubscribers**

All models are inherited from class FvQuery that provides all common features.
Additional ModelContests and ModelCompetitors has some specific methods related with this data types.

### ORM Examples

Let's look into some examples.

Get one competitor by ID:

```php
    $competitor = ModelCompetitors::query()->findByPK( 1 );
```
    
or

```php
    // second param "true" means that we try to get Cached version, if it was fetched before
    $competitor = new FV_Competitor( 1, true );   
```

Get one contest by ID:

```php
    $contest = ModelContest::query()->findByPK( 1 );
 ```
       
or

```php
    // second param "true" means that we try to get Cached version, if it was fetched before
    $contest = new FV_Contest( 1, true );   
```
    
Get 10 top voted contest entries:

```php
    $winners_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->set_sort_by_type( 'popular' )
      ->limit( 10 )
      ->find();
```
    
Get contest winners:

```php
    $winners_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->where_custom('place', 'IS NOT NULL')
      ->limit( get_option('fotov-leaders-count', 3) )
      ->sort_by('place', 'ASC')
      ->find();
```
    
Get contest 1st place winner:

```php
    $winner_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->where_custom('place', 'IS NOT NULL')
      ->limit( 1 )
      ->sort_by('place', 'ASC')
      ->findRow();
```

Get contest 2th place winner:

```php
    $winner2_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->limit( 1 )
      ->offset( 1 )
      ->sort_by('place', 'ASC')
      ->findRow();
```

Get contest entries count:

```php
    $count_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id) )
      ->find( true );
```

Get contest entries count ( on moderation ):

```php
    $count_moderation_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_MODERATION) )
      ->find( true );
```

## ORM Table of Contents

* Query execute methods 
    * [findRow](#markdown-header-findrow_1)
    * [find](#markdown-header-find_1)
    * [findVar](#markdown-header-findvar_1)
    * [findByPK](#markdown-header-findbypk_1)
    * [delete](#markdown-header-delete_3)
    * [insert](#markdown-header-insert_1)
    * [update](#markdown-header-update_1)
    * [updateByPK](#markdown-header-updatebypk_1)
    * [updateOrInsert](#markdown-header-updateorinsert_1)
    * [total_count](#markdown-header-total_count_1)

* Query bild methods
    * [resetParam](#markdown-header-resetparam_1)
    * [set_searchable_fields](#markdown-header-set_searchable_fields_1)
    * [set_primary_key](#markdown-header-set_primary_key_1)
    * [what_field](#markdown-header-what_field_1)
    * [what_fields](#markdown-header-what_fields_1)
    * [limit](#markdown-header-limit_1)
    * [offset](#markdown-header-offset_1)
    * [sort_by](#markdown-header-sort_by_1)
    * [order](#markdown-header-order_1)
    * [group_by](#markdown-header-group_by_1)
    * [where](#markdown-header-where_1)
    * [where_custom](#markdown-header-where_custom_1)
    * [where_custom_sql](#markdown-header-where_custom_sql_1)
    * [where_not](#markdown-header-where_not_1)
    * [where_null](#markdown-header-where_null_1)
    * [where_not_null](#markdown-header-where_not_null_1)
    * [where_like](#markdown-header-where_like_1)
    * [where_not_like](#markdown-header-where_not_like_1)
    * [where_lt](#markdown-header-where_lt_1)
    * [where_lte](#markdown-header-where_lte_1)
    * [where_gt](#markdown-header-where_gt_1)
    * [where_gte](#markdown-header-where_gte_1)
    * [where_in](#markdown-header-where_in_1)
    * [where_not_in](#markdown-header-where_not_in_1)
    * [where_any](#markdown-header-where_any_1)
    * [where_all](#markdown-header-where_all_1)
    * [where_later](#markdown-header-where_later_1)
    * [where_early](#markdown-header-where_early_1)
    * [search](#markdown-header-search_1)
    * [leftJoin](#markdown-header-leftjoin_1)
    * [join](#markdown-header-join_1)
    
## ORM executable methods (that returns results from database)

Progressively build up a query to get results using an easy to understand
DSL.

---

### findRow

Compose & execute our query.

**Usage:**
```php
->findRow(  ): OBJECT
```

Can be user for retrieve only one row



**Return Value:**

row



---

### find

Compose & execute our query.

**Usage:**

```php
->find( boolean $only_count = false, boolean $get_var = false, string $res_type = OBJECT ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$only_count` | **boolean** | Whether to only return the row count |
| `$get_var` | **boolean** |  |
| `$res_type` | **string** | Optional. Any of ARRAY_A  or  ARRAY_N  or  OBJECT  or  OBJECT_K constants. |




---

### findVar

Return queried variable

**Usage:**

```php
->findVar(  ): string
```







---

### findByPK

find one record with All fields in table by Primary KEY

**Usage:**

```php
->findByPK( integer $id, boolean $from_cache = false, string $res_type = OBJECT ): object|array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** |  |
| `$from_cache` | **boolean** |  |
| `$res_type` | **string** | Optional.     Any of ARRAY_A  or  ARRAY_N  or  OBJECT  or  OBJECT_K constants. |




---

### delete

Delete record from table by PRIMARY KEY

**Usage:**

```php
->delete(  $id ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **** | int |


**Return Value:**

MySQL query result



---

### insert

Insert record into table using Wordpress Insert Function and return ID

**Usage:**

```php
->insert( array $data ): integer
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |


**Return Value:**

Last inserted ID



---

### update

Update record by simple condition using Wordpress Update Function
Comdition may be array, int or false

**Example:**

```php
ModelCometitors::query()->update(
       array('name'=>'Test'),                // DATA
       array( 'contest_id' =>1)              // Condition
);
```

**Usage:**

```php
->update( array $data, mixed $condition = false ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$condition` | **mixed** | Record ID or |


**Return Value:**

MySQL query result



---

### updateByPK

Update record by Primary KEY using Wordpress Update Function

**Example:**

```php
ModelCompetitors::query()->updateByPK(
       array('name'=>'Test'),                // DATA
       10        // PK ID
);
```

**Usage:**

```php
->updateByPK( array $data, integer $pkID ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$pkID` | **integer** | Record ID |


**Return Value:**

MySQL query result



---

### updateOrInsert

Fetch all rows with $default params
If nothing found - create new, else update one parameter for exists

**Usage:**

```php
->updateOrInsert(  $key,  $value,  $default ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** | string |
| `$value` | **** | mixed |
| `$default` | **** | array       Data for Insert |



---

### total_count

Runs the same query as find, but with no limit and don't retrieve the
results, just the total items found.

**Example:**

```php
 ModelCompetitors::q()
     ->where( 'contest_id', 10 )
     ->total_count();    
```
*the same as*
```php
 ModelCompetitors::q()
     ->where( 'contest_id', 10 )
     ->find( true );    
```

**Usage:**

```php
->total_count(): integer
```

**Return Value:**

integer


---

## ORM query build methods

### resetParam

Reset one field, can used for change Sort / Where

**Usage:**

```php
->resetParam( string $param ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$param` | **string** |  |


**Return Value:**

self



---

### set_searchable_fields

Set the fields to include in the search.

**Usage:**

```php
->set_searchable_fields( array $fields ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fields` | **array** |  |




---

### set_primary_key

Set the primary key column.

**Usage:**

```php
->set_primary_key( string $primary_key ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$primary_key` | **string** |  |




---

### what_field

Set field to select

**Usage:**

```php
->what_field( string $field ): self
```



* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string** | Ex.: SUM(id) |


**Return Value:**

self



---

### what_fields

Set field to select from database

**Usage:**

```php
->what_fields( array $fields, boolean $join = false ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->what_fields( array('id', 'name', 'contest_id') )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fields` | **array** | Ex.: ["id", "name"] |
| `$join` | **boolean** |  |




---

### limit

Set the maximum number of results to return at once.

**Usage:**

```php
->limit( integer $limit ): self
```

**Example:**

```php
 ModelCompetitors::q()->limit( 5 )->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** |  |


**Return Value:**

self



---

### offset

Set the offset to use when calculating results.

**Usage:**

```php
->offset( integer $offset ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **integer** |  |


**Return Value:**

self



---

### sort_by

Set the column we should sort by.

**Usage:**

```php
->sort_by( string $sort_by_field, string $order = 'ASC' ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sort_by_field` | **string** |  |
| `$order` | **string** |  |


**Return Value:**

self



---

### order

Set the order we should sort by.

**Usage:**

```php
->order( string $order ): self
```



* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$order` | **string** |  |


**Return Value:**

self



---

### group_by

Set the group we should group by.

**Usage:**

```php
->group_by( string $group ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$group` | **string** |  |


**Return Value:**

self



---

### where

Add a `=` clause to the search query.

**Usage:**

```php
->where( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |




---

### where_custom

Add a custom WHERE clause to the search query.

**Usage:**

```php
->where_custom( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_custom_sql

Add a custom WHERE clause to the search query.

**Usage:**

```php
->where_custom_sql( string $sql ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sql` | **string** |  |


**Return Value:**

self



---

### where_not

Add a `!=` clause to the search query.

**Usage:**

```php
->where_not( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_null

Add IS NULL clause to the search query.

**Usage:**

```php
->where_null( string $column ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |


**Return Value:**

self



---

### where_not_null

Add IS NOT NULL clause to the search query.

**Usage:**

```php
->where_not_null( string $column ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_not_null('image_id')
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |


**Return Value:**

self



---

### where_like

Add a `LIKE` clause to the search query.

**Usage:**

```php
->where_like( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_like('name', "search text")
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_not_like

Add a `NOT LIKE` clause to the search query.

**Usage:**

```php
->where_not_like( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_not_like('name', "no search text")
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_lt

Add a `<` clause to the search query.

**Usage:**

```php
->where_lt( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_lt('name', 50)
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_lte

Add a `<=` clause to the search query.

**Usage:**

```php
->where_lte( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_gt

Add a `>` clause to the search query.

**Usage:**

```php
->where_gt( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_gte

Add a `>=` clause to the search query.

**Usage:**

```php
->where_gte( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_in

Add an `IN` clause to the search query.

**Usage:**

```php
->where_in( string $column, array $in ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_in( 'id', array(10,11,12,13) )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$in` | **array** |  |


**Return Value:**

self



---

### where_not_in

Add a `NOT IN` clause to the search query.

**Usage:**

```php
->where_not_in( string $column, array $not_in ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_not_in( 'id', array(10,11,12,13) )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$not_in` | **array** |  |


**Return Value:**

self



---

### where_any

Add an OR statement to the where clause (e.g. (var = foo OR var = bar OR
var = baz)).

**Usage:**

```php
->where_any( array $where ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_any( array('id'=>1, 'name'=>'test') )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$where` | **array** |  |


**Return Value:**

self



---

### where_all

Add an AND statement to the where clause (e.g. (var1 = foo AND var2 = bar
AND var3 = baz)).

**Usage:**

```php
->where_all( array $where ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_all( array('id'=>1, 'name'=>'test') )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$where` | **array** |  |


**Return Value:**

self



---

### where_later

Add an AND statement to the where clause
date(field) >= date(param)

**Usage:**

```php
->where_later( string $column, \timestamp $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_later( 'date_start', time() )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **\timestamp** |  |




---

### where_early

Add an AND statement to the where clause
date(field) <= date(param)

**Usage:**

```php
->where_early( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_early( 'date_start', time() )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### search

Get models where any of the designated fields match the given value.

**Usage:**

```php
->search( string $search_term ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$search_term` | **string** |  |


**Return Value:**

self



---

### total_count

Runs the same query as find, but with no limit and don't retrieve the
results, just the total items found.

**Usage:**

```php
->total_count(  ): integer
```







---

### leftJoin

Creates and adds a left join to the query.

**Usage:**

```php
->leftJoin( string $join_table, string $alias, string $condition, array $fields = array(), array $where = '' ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->limit( 5 )
     ->leftJoin('wp_fv_contest', 'c', 'c.id = t.contest_id')
     ->what_fields( array('t.*', 'c.name') )
     ->find();

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$join_table` | **string** | The table name to join. |
| `$alias` | **string** | The alias of the join table. |
| `$condition` | **string** | The condition for the join. |
| `$fields` | **array** | How fields take from join table |
| `$where` | **array** | Where condition |


**Return Value:**

the static query class



---

### join

Creates and adds a join to the query.

**Usage:**

```php
->join( string $join_type, string $join_table, string $alias, string $condition, array $fields = array(), boolean|array $where = false ): self
```

**Example:**

```php
  ->join('wp_fv_votes', 'v', 'v.post_id = t.id');
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$join_type` | **string** | Join type ('LEFT OUTER JOIN', 'RIGHT JOIN', etc.) |
| `$join_table` | **string** | The table name to join. |
| `$alias` | **string** | The alias of the join table. |
| `$condition` | **string** | The condition for the join. |
| `$fields` | **array** | How fields take from join table |
| `$where` | **boolean or array** | Where condition |


**Return Value:**

the static query class



---

### compose_where_sql

Compose the actual SQL WHERE query

**Usage:**

```php
->compose_where_sql(  ): string
```







---

### compose_query

Compose the actual SQL query from all of our filters and options.

**Usage:**

```php
->compose_query( boolean $only_count = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$only_count` | **boolean** | Whether to only return the row count |




---

## FvQuery

Progressively build up a query to get results using an easy to understand
DSL.



* Full name: \FvQuery


### __construct



**Usage:**

```php
->__construct(  )
```







---

### __toString

Return the string representation of the query.

**Usage:**

```php
->__toString(  ): string
```







---

### findRow

Compose & execute our query.

**Usage:**

```php
->findRow(  ): OBJECT
```

Can be user for retrieve only one row



**Return Value:**

row



---

### find

Compose & execute our query.

**Usage:**

```php
->find( boolean $only_count = false, boolean $get_var = false, string $res_type = OBJECT ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$only_count` | **boolean** | Whether to only return the row count |
| `$get_var` | **boolean** |  |
| `$res_type` | **string** | Optional. Any of ARRAY_A  or  ARRAY_N  or  OBJECT  or  OBJECT_K constants. |




---

### findVar

Return queried variable

**Usage:**

```php
->findVar(  ): string
```







---

### findByPK

find one record with All fields in table by Primary KEY

**Usage:**

```php
->findByPK( integer $id, boolean $from_cache = false, string $res_type = OBJECT ): object|array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **integer** |  |
| `$from_cache` | **boolean** |  |
| `$res_type` | **string** | Optional.     Any of ARRAY_A  or  ARRAY_N  or  OBJECT  or  OBJECT_K constants. |




---

### delete

Delete record from table by PRIMARY KEY

**Usage:**

```php
->delete(  $id ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$id` | **** | int |


**Return Value:**

MySQL query result



---

### insert

Insert record into table using Wordpress Insert Function and return ID

**Usage:**

```php
->insert( array $data ): integer
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |


**Return Value:**

Last inserted ID



---

### update

Update record by simple condition using Wordpress Update Function
Comdition may be array, int or false

**Example:**

```php
ModelCompetitors::query()->update(
       array('name'=>'Test'),                // DATA
       array( 'contest_id' =>1)              // Condition
);
```

**Usage:**

```php
->update( array $data, mixed $condition = false ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$condition` | **mixed** | Record ID or |


**Return Value:**

MySQL query result



---

### updateByPK

Update record by Primary KEY using Wordpress Update Function

**Example:**

```php
ModelCompetitors::query()->updateByPK(
       array('name'=>'Test'),                // DATA
       10        // PK ID
);

**Usage:**

```php
->updateByPK( array $data, integer $pkID ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$data` | **array** |  |
| `$pkID` | **integer** | Record ID |


**Return Value:**

MySQL query result



---

### updateOrInsert

Fetch all rows with $default params
If nothing found - create new, else update one parameter for exists

**Usage:**

```php
->updateOrInsert(  $key,  $value,  $default ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **** | string |
| `$value` | **** | mixed |
| `$default` | **** | array       Data for Insert |




---


## ORM query build methods


### resetParam

Reset one field, can used for change Sort / Where

**Usage:**

```php
->resetParam( string $param ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$param` | **string** |  |


**Return Value:**

self



---

### set_searchable_fields

Set the fields to include in the search.

**Usage:**

```php
->set_searchable_fields( array $fields ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fields` | **array** |  |




---

### set_primary_key

Set the primary key column.

**Usage:**

```php
->set_primary_key( string $primary_key ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$primary_key` | **string** |  |




---

### what_field

Set field to select

**Usage:**

```php
->what_field( string $field ): self
```



* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$field` | **string** | Ex.: SUM(id) |


**Return Value:**

self



---

### what_fields

Set field to select from database

**Usage:**

```php
->what_fields( array $fields, boolean $join = false ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->what_fields( array('id', 'name', 'contest_id') )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$fields` | **array** | Ex.: ["id", "name"] |
| `$join` | **boolean** |  |




---

### limit

Set the maximum number of results to return at once.

**Usage:**

```php
->limit( integer $limit ): self
```

**Example:**

```php
 ModelCompetitors::q()->limit( 5 )->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$limit` | **integer** |  |


**Return Value:**

self



---

### offset

Set the offset to use when calculating results.

**Usage:**

```php
->offset( integer $offset ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$offset` | **integer** |  |


**Return Value:**

self



---

### sort_by

Set the column we should sort by.

**Usage:**

```php
->sort_by( string $sort_by_field, string $order = 'ASC' ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sort_by_field` | **string** |  |
| `$order` | **string** |  |


**Return Value:**

self



---

### order

Set the order we should sort by.

**Usage:**

```php
->order( string $order ): self
```



* **Warning:** this method is **deprecated**. This means that this method will likely be removed in a future version.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$order` | **string** |  |


**Return Value:**

self



---

### group_by

Set the group we should group by.

**Usage:**

```php
->group_by( string $group ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$group` | **string** |  |


**Return Value:**

self



---

### where

Add a `=` clause to the search query.

**Usage:**

```php
->where( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |




---

### where_custom

Add a custom WHERE clause to the search query.

**Usage:**

```php
->where_custom( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_custom_sql

Add a custom WHERE clause to the search query.

**Usage:**

```php
->where_custom_sql( string $sql ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$sql` | **string** |  |


**Return Value:**

self



---

### where_not

Add a `!=` clause to the search query.

**Usage:**

```php
->where_not( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_null

Add IS NULL clause to the search query.

**Usage:**

```php
->where_null( string $column ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |


**Return Value:**

self



---

### where_not_null

Add IS NOT NULL clause to the search query.

**Usage:**

```php
->where_not_null( string $column ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_not_null('image_id')
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |


**Return Value:**

self



---

### where_like

Add a `LIKE` clause to the search query.

**Usage:**

```php
->where_like( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_like('name', "search text")
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_not_like

Add a `NOT LIKE` clause to the search query.

**Usage:**

```php
->where_not_like( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_not_like('name', "no search text")
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_lt

Add a `<` clause to the search query.

**Usage:**

```php
->where_lt( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_lt('name', 50)
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_lte

Add a `<=` clause to the search query.

**Usage:**

```php
->where_lte( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_gt

Add a `>` clause to the search query.

**Usage:**

```php
->where_gt( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_gte

Add a `>=` clause to the search query.

**Usage:**

```php
->where_gte( string $column, string $value ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### where_in

Add an `IN` clause to the search query.

**Usage:**

```php
->where_in( string $column, array $in ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_in( 'id', array(10,11,12,13) )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$in` | **array** |  |


**Return Value:**

self



---

### where_not_in

Add a `NOT IN` clause to the search query.

**Usage:**

```php
->where_not_in( string $column, array $not_in ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_not_in( 'id', array(10,11,12,13) )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$not_in` | **array** |  |


**Return Value:**

self



---

### where_any

Add an OR statement to the where clause (e.g. (var = foo OR var = bar OR
var = baz)).

**Usage:**

```php
->where_any( array $where ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_any( array('id'=>1, 'name'=>'test') )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$where` | **array** |  |


**Return Value:**

self



---

### where_all

Add an AND statement to the where clause (e.g. (var1 = foo AND var2 = bar
AND var3 = baz)).

**Usage:**

```php
->where_all( array $where ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_all( array('id'=>1, 'name'=>'test') )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$where` | **array** |  |


**Return Value:**

self



---

### where_later

Add an AND statement to the where clause
date(field) >= date(param)

**Usage:**

```php
->where_later( string $column, \timestamp $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_later( 'date_start', time() )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **\timestamp** |  |




---

### where_early

Add an AND statement to the where clause
date(field) <= date(param)

**Usage:**

```php
->where_early( string $column, string $value ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->where_early( 'date_start', time() )
     ->limit( 5 )
     ->find();
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$column` | **string** |  |
| `$value` | **string** |  |


**Return Value:**

self



---

### search

Get models where any of the designated fields match the given value.

**Usage:**

```php
->search( string $search_term ): self
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$search_term` | **string** |  |


**Return Value:**

self


---

### leftJoin

Creates and adds a left join to the query.

**Usage:**

```php
->leftJoin( string $join_table, string $alias, string $condition, array $fields = array(), array $where = '' ): self
```

**Example:**

```php
 ModelCompetitors::q()
     ->limit( 5 )
     ->leftJoin('wp_fv_contest', 'c', 'c.id = t.contest_id')
     ->what_fields( array('t.*', 'c.name') )
     ->find();

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$join_table` | **string** | The table name to join. |
| `$alias` | **string** | The alias of the join table. |
| `$condition` | **string** | The condition for the join. |
| `$fields` | **array** | Please use ->what_fields() instead |
| `$where` | **array** | Please use ->where() instead |


**Return Value:**

the static query class



---

### join

Creates and adds a join to the query.

**Usage:**

```php
->join( string $join_type, string $join_table, string $alias, string $condition, array $fields = array(), boolean|array $where = false ): self
```

**Example:**

```php
  ->join('wp_fv_votes', 'v', 'v.post_id = t.id');
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$join_type` | **string** | Join type ('LEFT OUTER JOIN', 'RIGHT JOIN', etc.) |
| `$join_table` | **string** | The table name to join. |
| `$alias` | **string** | The alias of the join table. |
| `$condition` | **string** | The condition for the join. |
| `$fields` | **array** | Please use ->what_fields() instead |
| `$where` | **boolean or array** | Please use ->where() instead |


**Return Value:**

the static query class


---



--------
> This document was automatically generated from source code comments on 2017-10-07 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)
