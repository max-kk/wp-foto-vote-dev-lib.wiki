# FV_Competitor class

Wrraper class with helper methods.
Handles generic competitor data and some database interaction.

## Table of Contents

* [FV_Competitor](#markdown-header-fv_competitor)
    * [__construct](#markdown-header-__construct)
    * [__get](#markdown-header-__get)
    * [getHeadingForTpl](#markdown-header-getheadingfortpl)
    * [getDescForTpl](#markdown-header-getdescfortpl)
    * [getSingleViewLink](#markdown-header-getsingleviewlink)
    * [getAdminLink](#markdown-header-getadminlink)
    * [getContest](#markdown-header-getcontest)
    * [getVotes](#markdown-header-getvotes)
    * [getAuthorName](#markdown-header-getauthorname)
    * [getAuthorLink](#markdown-header-getauthorlink)
    * [getImageUrl](#markdown-header-getimageurl)
    * [getImageArr](#markdown-header-getimagearr)
    * [getThumbArr](#markdown-header-getthumbarr)
    * [getThumbUrl](#markdown-header-getthumburl)
    * [getPlaceCaption](#markdown-header-getplacecaption)
    * [getAuthorEmail](#markdown-header-getauthoremail)
    * [delete](#markdown-header-delete)
    * [rotateImage](#markdown-header-rotateimage)
    * [approve](#markdown-header-approve)


## FV_Competitor

Class FV_Competitor



* Full name: \FV_Competitor
* Parent class: 
* This class implements: \FV_Competitor_ABS


### __construct



```php
FV_Competitor::__construct( integer|object $object, boolean $from_cache = false, boolean $get_meta = false, boolean|array $meta_data = false ): \FV_Competitor
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$object` | **integer or object** | Contest or init. |
| `$from_cache` | **boolean** |  |
| `$get_meta` | **boolean** | Preload meta |
| `$meta_data` | **boolean or array** | Used by ModelCompetitors::find when prefetch Meta |




---

### __get

Magic __get method for get contest params

```php
FV_Competitor::__get( string $key ): mixed
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$key` | **string** | Key name. |




---

### getHeadingForTpl



```php
FV_Competitor::getHeadingForTpl( string $type = 'list', null|object $contest = null ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** | 'list' or 'single' or 'winner' |
| `$contest` | **null or object** |  |




---

### getDescForTpl



```php
FV_Competitor::getDescForTpl( string $type = 'list' ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$type` | **string** | 'list' or 'single' or 'winner' |




---

### getSingleViewLink

Return link to competitor page

```php
FV_Competitor::getSingleViewLink(  ): string
```





**Return Value:**

URL http://test.com/contest_photo/123/



---

### getAdminLink

Return link to Admin page

```php
FV_Competitor::getAdminLink(  ): string
```





**Return Value:**

URL /wp-admin/admin.php?page=fv&show=competitors&contest=1&order=DESC&orderby=id&paged=1&s=90&search_where=id



---

### getContest



```php
FV_Competitor::getContest( boolean $cached = true ): \FV_Contest
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$cached` | **boolean** |  |




---

### getVotes



```php
FV_Competitor::getVotes( object|boolean $contest = false, string|boolean $contest_voting_type = false,  $rating_format = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$contest` | **object or boolean** |  |
| `$contest_voting_type` | **string or boolean** |  |
| `$rating_format` | **** |  |




---

### getAuthorName



```php
FV_Competitor::getAuthorName(  ): string
```







---

### getAuthorLink



```php
FV_Competitor::getAuthorLink(  ): string
```







---

### getImageUrl



```php
FV_Competitor::getImageUrl(  ): string
```







---

### getImageArr



```php
FV_Competitor::getImageArr(  ): string
```







---

### getThumbArr



```php
FV_Competitor::getThumbArr( boolean|array $thumb_size = array() ): array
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



```php
FV_Competitor::getThumbUrl( boolean|array $thumb_size = false ): array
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



```php
FV_Competitor::getPlaceCaption( integer|string $place = '' ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$place` | **integer or string** |  |




---

### getAuthorEmail



```php
FV_Competitor::getAuthorEmail( boolean $force = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$force` | **boolean** | Force to fetch Email via get_userdata() if not queried |


**Return Value:**

Email



---

### delete



```php
FV_Competitor::delete( boolean $send_notify = true, string $admin_comment = '' ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$send_notify` | **boolean** | Do we need call mail notify? (set False if mass delete with Contest) |
| `$admin_comment` | **string** |  |




---

### rotateImage

Rotate image and thumbnails

```php
FV_Competitor::rotateImage( integer $angle,  $detailed_res ): array|boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$angle` | **integer** |  |
| `$detailed_res` | **** |  |




---

### approve



```php
FV_Competitor::approve( boolean $send_notify = true, string $admin_comment = '' ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$send_notify` | **boolean** | Do we need call mail notify? |
| `$admin_comment` | **string** |  |





--------
> This document was automatically generated from source code comments on 2017-09-26 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)
