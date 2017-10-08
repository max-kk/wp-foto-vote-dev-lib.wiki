Wrraper class with helper methods.

Handles generic competitor data and some database interaction.

## Examples

[[List of available fields can be found here >>|Objects-fields]]

**Get competitor Instance**

Get competitor with using ORM by ID:

```php
    $competitor = ModelCompetitors::query()->findByPK( 1 );
```

Get competitors with using ORM:

```php
    $competitors = ModelCompetitors::query()
    ->where( 'contest_id', 2 )
    ->find();

    foreach($competitors as $competitor) {
      // use $competitor
    }
```
    
or use FV_Competitor class

```php
    // second param "true" means that we try to get Cached version, if it was fetched before
    $competitor = new FV_Competitor( 1, true );   
```

**Get data**

```php    
    echo $competitor->getVotes();   
    echo $competitor->name;   
    echo $competitor->description; 
```

**Update data**

```php    
    $competitor->name = "New entry PUBLISHED";   
    $competitor->status = FV_Competitor::PUBLISHED;   
    $competitor->save();    
```

**Delete**

```php    
    $competitor->delete();    
```
## Methods

* [FV_Competitor](#fv_competitor)
    * [__construct](#__construct)
    * [getHeadingForTpl](#getheadingfortpl)
    * [getDescForTpl](#getdescfortpl)
    * [getSingleViewLink](#getsingleviewlink)
    * [getAdminLink](#getadminlink)
    * [getContest](#getcontest)
    * [getVotes](#getvotes)
    * [getAuthorName](#getauthorname)
    * [getAuthorLink](#getauthorlink)
    * [getImageUrl](#getimageurl)
    * [getImageArr](#getimagearr)
    * [getThumbArr](#getthumbarr)
    * [getThumbUrl](#getthumburl)
    * [getPlaceCaption](#getplacecaption)
    * [getAuthorEmail](#getauthoremail)
    * [delete](#delete)
    * [approve](#approve)
    * [save](#save)


### __construct

```php
__construct( integer|object $object, boolean $from_cache = false, boolean $get_meta = false, boolean|array $meta_data = false ): \FV_Competitor
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$object` | **integer or object** | Contest or init. |
| `$from_cache` | **boolean** |  |
| `$get_meta` | **boolean** | Preload meta |
| `$meta_data` | **boolean or array** | Used by ModelCompetitors::find when prefetch Meta |




---

### getHeadingForTpl

Used in template files (single_item.php, list_item.php, etc)
for retrieve photo Heading with using template from settings

**FILTER** :: apply_filters('fv/public/competitor/get_tpl_heading', $HEADING, $type, $this)

**Usage:**

```php
->getHeadingForTpl( string $type = 'list', null|object $contest = null ): string
```

**Example:**

```php
echo $competitor->getHeadingForTpl('list');
// or
echo $competitor->getHeadingForTpl('single');
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** | 'list' or 'single' or 'winner' |
| `$contest` | **null or object** |  |




---

### getDescForTpl

Used in template files (single_item.php, list_item.php, etc)
for retrieve photo Description with using template from settings

**FILTER** :: apply_filters('fv/public/competitor/get_tpl_heading', $HEADING, $type, $this)

**Usage:**

```php
->getDescForTpl( string $type = 'list' ): string
```

**Example:**

```php
echo $competitor->getDescForTpl('list');
// or
echo $competitor->getDescForTpl('single');
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** | 'list' or 'single' or 'winner'* |




---

### getSingleViewLink

Return link to competitor page

**Usage:**

```php
->getSingleViewLink(  ): string
```

**Example:**

```php
<a href="<?php echo esc_url($competitor->getSingleViewLink()); ?>">view</a>
```



**Return Value:**

URL http://test.com/contest_photo/123/



---

### getAdminLink

Return link to Admin page

**Usage:**

```php
->getAdminLink(  ): string
```





**Return Value:**

URL /wp-admin/admin.php?page=fv&show=competitors&contest=1&order=DESC&orderby=id&paged=1&s=90&search_where=id



---

### getContest



**Usage:**

```php
->getContest( boolean $cached = true ): \FV_Contest
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cached` | **boolean** |  |




---

### getVotes

Get competitor Votes count (or rating)

**Usage:**

```php
->getVotes( object|boolean $contest = false, string|boolean $contest_voting_type = false, string|boolean $rating_format = false ): string
```

**Example:**

```php
echo $competitor->getVotes();
// or
echo $competitor->getVotes( $contest );
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$contest` | **object or boolean** |  |
| `$contest_voting_type` | **string or boolean** |  |
| `$rating_format` | **string or boolean** | 'rate' or 'total_count' or 'only_numbers' |




---

### getAuthorName

Get uploader user name (if uploaded by registered user)

**Usage:**

```php
->getAuthorName(  ): string
```







---

### getAuthorLink



**Usage:**

```php
->getAuthorLink(  ): string
```







---

### getAuthorAvatarHtml



**Usage:**

```php
->getAuthorAvatarHtml( integer $size = 50 ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$size` | **integer** |  |




---

### getImageUrl

Get src of competitor original image

**Usage:**

```php
->getImageUrl(  ): string
```

**Example:**

```php
echo $competitor->getImageUrl();
// or
<img src="<?php echo esc_url($competitor->getImageUrl()); ?>" atl="<?php echo esc_attr($competitor->name); ?>"/>
```





---

### getImageArr

Do not used

**Usage:**

```php
->getImageArr(  ): string
```







---

### getThumbArr

Return thumbnail SRC array, similar to wp_get_attachment_image_src()

**Usage:**

```php
->getThumbArr( boolean|array $thumb_size = array() ): array
```

**Example:**

```php
$thumb = $competitor->getThumbArr();
printf('<img src="%s" width="%d" height="%d" atl="%s"/>', esc_url($thumb[0]), esc_attr($thumb[1]), esc_url(esc_attr[2]), esc_attr($competitor->name));
// or
printf('<img src="%s" width="%d" height="%d" atl="%s"/>', esc_url($thumb[0]), esc_attr($thumb[1]), esc_url(esc_attr[2]), esc_attr($competitor->getHeadingForTpl()));
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$thumb_size` | **boolean or array** | array {
'width'     => 220,
'height'    => 220,
'crop'      => true,
'size_name' => 'fv-thumb',
} |




---

### getThumbUrl

Return thumbnail SRC url, similar to wp_get_attachment_image_src()

**Usage:**

```php
->getThumbUrl( boolean|array $thumb_size = false ): array
```

**Example:**

```php
printf('<img src="%s" width="200" atl="%s"/>', esc_url($competitor->getThumbUrl()), esc_attr($competitor->name));
// or
printf('<img src="%s" atl="%s"/>', esc_url($competitor->getThumbUrl()), esc_attr($competitor->name));
// or get with custom size
printf('<img src="%s" atl="%s" width="250"/>',
 esc_url($competitor->getThumbUrl(array('width'=>250, 'height'=>0, 'crop'=>0, 'size_name'=>'fv_250w'))),
 esc_attr($competitor->name)
);
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$thumb_size` | **boolean or array** | array {
'width'     => 220,
'height'    => 220,
'crop'      => true,
'size_name' => 'fv-thumb',
} |




---

### getPlaceCaption

Get translated winner place cation
Example: "1 place"

**Usage:**

```php
->getPlaceCaption( integer|string $place = '' ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$place` | **integer or string** |  |




---

### getAuthorEmail



**Usage:**

```php
->getAuthorEmail( boolean $force = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$force` | **boolean** | Force to fetch Email via get_userdata() if not queried |


**Return Value:**

Email



---

### delete

Delete competitor from database

**Usage:**

```php
->delete( boolean $send_notify = true, string $admin_comment = '' ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$send_notify` | **boolean** | Do we need call mail notify? (set False if mass delete with Contest) |
| `$admin_comment` | **string** | Text comment, that admin can add while approving photo on Moderation page |




---

### approve

Set competitor status "Published" from "On Moderation"
Also send email to user, if $send_notify is True

**Usage:**

```php
->approve( boolean $send_notify = true, string $admin_comment = '' ): boolean
```

**Example:**

```php
$competitor->approve( true );
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$send_notify` | **boolean** | Do we need call mail notify? |
| `$admin_comment` | **string** | Text comment, that admin can add while approving photo on Moderation page |


---

### save

Save changes to database

**Usage:**

```php
->save(): boolean
```

**Example:**

```php
$competitor->name = "Test 00";
$competitor->description .= " updated";
$competitor->save();
```

----

> This document was automatically generated from source code comments on 2017-10-08 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)
