Wrapper class with helper methods.

Handles generic Contest data and some database interaction.


## Examples

[[List of available fields can be found here >>|Objects-fields]]

**Get competitor Instance**

Get competitor with using ORM by ID:

```php
    $contest= ModelContest::query()->findByPK( 1 );
```

Get contests that not yet started with using ORM:

```php
    $contests = ModelContest::query()
    ->where_later( 'date_start', current_time('timestamp') )
    ->find();

    foreach($contests as $contest) {
      // use $contest
    }
```
    
or use FV_Contestclass

```php
    // second param "true" means that we try to get Cached version, if it was fetched before
    $contest = new FV_Contest( 1, true );   
```

**Get data**

```php    
    echo $contest->name;   
    echo $contest->date_start;   
    echo $contest->getDescription(); 
```

**Update data**

```php    
    $contest->name = "New contest";   
    $contest->save();    
```

**Delete**

```php    
    $contest->delete();    
```
## Methods

* [FV_Contest](#markdown-header-fv_contest)
    * [__construct](#markdown-header-__construct_1)
    * [isVotingDatesActive](#markdown-header-isvotingdatesactive)
    * [isVotingDatesFutureActive](#markdown-header-isvotingdatesfutureactive)
    * [isUploadActive](#markdown-header-isuploadactive)
    * [isUploadDatesActive](#markdown-header-isuploaddatesactive)
    * [isUploadDatesFutureActive](#markdown-header-isuploaddatesfutureactive)
    * [isModerationActive](#markdown-header-ismoderationactive)
    * [isFinished](#markdown-header-isfinished)
    * [getStatusText](#markdown-header-getstatustext)
    * [isManualWinnersPick](#markdown-header-ismanualwinnerspick)
    * [setDescription](#markdown-header-setdescription)
    * [getDescription](#markdown-header-getdescription)
    * [getWinnersPickTitle](#markdown-header-getwinnerspicktitle)
    * [getPublicUrl](#markdown-header-getpublicurl)
    * [getAdminUrl](#markdown-header-getadminurl)
    * [getCoverID](#markdown-header-getcoverid)
    * [getCoverImageUrl](#markdown-header-getcoverimageurl)
    * [getCoverThumbArr](#markdown-header-getcoverthumbarr)
    * [getCoverThumbUrl](#markdown-header-getcoverthumburl)
    * [getCompetitorsCount](#markdown-header-getcompetitorscount)
    * [getCompetitors](#markdown-header-getcompetitors)
    * [finish](#markdown-header-finish)
    * [resetWinners](#markdown-header-resetwinners)
    * [delete](#markdown-header-delete_1)

### __construct



```php
__construct( integer|object $object, boolean $from_cache = false )
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$object` | **integer or object** | Contest or init. |
| `$from_cache` | **boolean** |  |




---

### isVotingDatesActive

Is Voting now Active?

```php
->isVotingDatesActive(  ): boolean
```







---

### isVotingDatesFutureActive

Is Voting Future Active?

```php
->isVotingDatesFutureActive(  ): boolean
```







---

### isUploadActive

Is Upload Active (Upload dates now Active && upload form ON in contest settings)?

```php
->isUploadActive(  ): boolean
```







---

### isUploadDatesActive

Is Upload dates now Active?

```php
->isUploadDatesActive(  ): boolean
```







---

### isUploadDatesFutureActive

Is Upload Future Active?

```php
->isUploadDatesFutureActive(  ): boolean
```







---

### isModerationActive

is Moderation active?

```php
->isModerationActive(  ): boolean
```







---

### isFinished

is contest Finished?

```php
->isFinished(  ): boolean
```







---

### getStatusText

Contest status as text ['finished' or 'draft' or 'live']

```php
->getStatusText(  ): boolean
```







---

### isManualWinnersPick



```php
->isManualWinnersPick(  ): boolean
```







---

### setDescription



```php
->setDescription(  $description ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$description` | **** |  |




---

### getDescription

Return contest Description from "Description & Rules" contest tab

```php
->getDescription(  ): string
```







---

### getWinnersPickTitle



```php
->getWinnersPickTitle(  ): boolean
```







---

### getPublicUrl

Return url where contest placed
Require "Page where contest placed" option

```php
->getPublicUrl(  ): string
```





**Return Value:**

Contest URL



---

### getAdminUrl



```php
->getAdminUrl( string $section = 'config', array $query_args = array() ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$section` | **string** |  |
| `$query_args` | **array** | ['query_key'=>'query_val'] |




---

### getCoverID

Return cover "image ID"

```php
->getCoverID(  ): integer|null
```







---

### getCoverImageUrl

Return image url with cover image SRC
If no "cover image" picked in settings - used first competitor image

```php
->getCoverImageUrl( array|boolean $thumb_size = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$thumb_size` | **array or boolean** |  |




---

### getCoverThumbArr

Return array with cover image thumbnail SRC, similar to wp_get_attachment_image_src()
If no "cover image" picked in settings - used first competitor image

```php
->getCoverThumbArr( array|boolean $thumb_size = false, boolean $full_url = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$thumb_size` | **array or boolean** |  |
| `$full_url` | **boolean** |  |




---

### getCoverThumbUrl

Return thumbnail url with cover image SRC
If no "cover image" picked in settings - used first competitor image

```php
->getCoverThumbUrl(  $thumb_size, boolean $full_url = false ): string
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$thumb_size` | **** |  |
| `$full_url` | **boolean** |  |




---

### getCompetitorsCount

Get competitors total count in contest
(depends on param $published return total or only PUBLISHED count)

```php
->getCompetitorsCount( boolean $published = true, boolean $cached = true ): integer
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$published` | **boolean** |  |
| `$cached` | **boolean** |  |




---

### getCompetitors

Get competitors in this contest
Helper function that uses ModelCompetitors to fetch data

```php
->getCompetitors( boolean $published = true, boolean $only_count = false, boolean $get_var = false, boolean $for_list = false, boolean $get_meta = false, boolean $prefetch_attachments = false, boolean $key_by = false ): array&lt;mixed,\FV_Competitor&gt;|null
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$published` | **boolean** |  |
| `$only_count` | **boolean** |  |
| `$get_var` | **boolean** |  |
| `$for_list` | **boolean** |  |
| `$get_meta` | **boolean** |  |
| `$prefetch_attachments` | **boolean** |  |
| `$key_by` | **boolean** |  |




---

### finish

Finis Contest and may be pick winners (if auto pick enabled)

```php
->finish(  )
```







---

### resetWinners

Reset Winners

```php
->resetWinners(  )
```







---

### delete

Delete Contest and all data from database ( competitors, votes, meta )

```php
->delete(  )
```

---

### save

Save changes to database

**Usage:**

```php
->save(): boolean
```

**Example:**

```php
$contest->name = "Test 00";
$contest->save();
```
