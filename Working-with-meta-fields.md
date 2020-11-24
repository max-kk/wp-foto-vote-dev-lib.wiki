Both in FV_Competitor and FV_Contest classes available meta() method that return FV_Abstract_Meta class.

All available methods for FV_Abstract_Meta you can find above. In examples used $competitor because contest meta mostly used by plugin core and do not usefull for users.

## Examples

[[How to get FV_Competitor class >>|FV_Competitor-class]]

```php
$competitor = new FV_Competitor( 1, true );
```

Get speified row from meta:

```php
$meta_row = $competitor->meta()->get_row('url');
echo $meta_row->value;
echo $meta_row->ID;
echo $meta_row->meta_key;    //  'url'
```

Get speified row value from meta:

```php
echo $competitor->meta()->get_value('url');
```

Update speified row value:

```php
if ( $meta_row = $competitor->meta()->get_row('url') ) {
    // Use ORM to update row by PRIMARY KEY
    ModelMeta::q()->updateByPK(
        array(
            'value'=>'http://test.com'
        ),
        $meta_row->ID
    );

    // Reset cached meta
    $competitor->meta()->_flush_meta();
    // Output new meta value
    echo $competitor->meta()->get_value('url');
}
```

Insert Comeptitor Meta:

```php
$competitor->meta()->create('user_name', 'MAX');

// OR //

ModelMeta::q()->insert( array(
    'contest_id'    => 1, // YOUR ID
    'contestant_id' => 234, // YOUR ID
    'meta_key'      => 'user_name', // YOUR KEY
    'custom'        => 1,
    'value'         => 'Test' // YOUR VALUE
) );                   
```

## Meta methods

* Common Meta methods
    * [get_row](#get_row)
    * [get_value](#get_value)
    * [get_custom_all](#get_custom_all)
    * [get_custom_all_flat](#get_custom_all_flat)
    
* System Meta methods
    * [get_all](#get_all)
    * [get_all_keyed](#get_all_keyed)
    * [get_all_flat](#get_all_flat)
    * [get_custom_all_as_string](#get_custom_all_as_string)
    * [_flush_meta](#_flush_meta)    




---

### get_row

Get Meta single Row by $meta_key

**Usage:**

```php
$competitor->meta()->get_row( string $meta_key ): object|false
```

**Example:**

```php
$meta_row = $competitor->meta()->get_row('url');
echo $meta_row->value;
echo $meta_row->ID;
echo $meta_row->meta_key;    //  'url'
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$meta_key` | **string** |  |




---

### get_value

Get Meta single Row Value by $meta_key

**Usage:**

```php
$competitor->meta()->get_value( string $meta_key ): string|false
```

**Example:**

```php
echo $competitor->meta()->get_value('url');
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$meta_key` | **string** |  |




---

### get_custom_all

Return all user meta KEYED by $key

**Usage:**

```php
$competitor->meta()->get_custom_all( string $key = 'meta_key' ): array
```

**Example:**

```php
$meta_rows = $competitor->meta()->get_custom_all();
foreach( $meta_rows as $meta_row ) {
 echo $meta_row->value;
 echo $meta_row->ID;
 echo $meta_row->meta_key;
}
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** | ID or meta_key |




---

### get_custom_all_flat

Get ALL user meta as a flat array
 [$key => $meta_value]

**Usage:**

```php
$competitor->meta()->get_custom_all_flat( string $key = 'meta_key' ): array
```


---

### get_all_keyed

**Example:**

```php
$meta_rows = $competitor->meta()->get_all_keyed('ID');
foreach( $meta_rows as $meta_row_ID as $meta_row_data ) {
 echo $meta_row->value;
 echo $meta_row->ID;
 echo $meta_row_ID
 echo $meta_row->meta_key;
}
```

**Usage:**

```php
$competitor->meta()->get_all_keyed( string $key = 'meta_key' ): array
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** | ID or meta_key |




---

### get_all_flat

Get ALL meta as a flat array
 [$key => $meta_value]

**Usage:**

```php
$competitor->meta()->get_all_flat( string $key = 'meta_key' ): array
```

**Example:**

```php
$meta_rows = $competitor->meta()->get_all_flat('meta_key');
foreach( $meta_rows as $meta_row_KEY as $meta_row_value ) {
 echo $meta_row_KEY;
 echo $meta_row_value;
}
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |



---

### get_all



**Usage:**

```php
$competitor->meta()->get_all(  ): array
```






**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** |  |




---

### get_custom_all_as_string

Get all user meta as a string (to display in admin)

**Usage:**

```php
$competitor->meta()->get_custom_all_as_string(  ): string
```







---




### _flush_meta

Let's clean all meta and later we will reload it

**Usage:**

```php
$competitor->meta()->_flush_meta(  )
```





--------
> This document was automatically generated from source code comments on 2017-10-09 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)