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

    $competitor = ModelCompetitors::query()->findByPK( 1 );
    
or

    // second param "true" means that we try to get Cached version, if it was fetched before
    $competitor = new FV_Competitor( 1, true );   

Get one contest by ID:

    $contest = ModelContest::query()->findByPK( 1 );
    
or

    // second param "true" means that we try to get Cached version, if it was fetched before
    $contest = new FV_Contest( 1, true );   


Get 10 top voted contest entries:

    $winners_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->set_sort_by_type( 'popular' )
      ->limit( 10 )
      ->find();

Get contest winners:

    $winners_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->where_custom('place', 'IS NOT NULL')
      ->limit( get_option('fotov-leaders-count', 3) )
      ->sort_by('place', 'ASC')
      ->find();

### ORM Query Params

-------

**where($column, $value)**

*Add a "$column = $value" clause to the search query.*

* @param  string $column
* @param  string $value

-------

### ORM Action Methods

-------

**find($only_count = false)**

*Common method to get array of rows.*

* @param  boolean $only_count - Whether to only return the row count

* @return array

-------

**findRow()**

*Common method to get one row.*

* @return object|false

-------

**findByPK($id, $from_cache = false)**

*Common method to get row by ID.*

* @param   int  $id
* @param   bool $from_cache - use memory cache or get fresh data?

* @return object|false

-------

**delete($id)**

*Delete row by ID.*

* @param   int  $id

* @return bool

-------

**insert($data)**

*Insert record into table using Wordpress Insert Function and return ID*

* @param array $data
* @param int $pkID Record ID

* @return bool MySQL query result
-------

**updateByPK($data, $pkID)**

*Update record into table using record ID*

* @param array $data
* @param int $pkID Record ID

* @return bool MySQL query result

## Data types fields

**Contest params:**

 * @property integer    **$id**
 * @property string     **$name**
 * @property string     **$date_start**
 * @property string     **$date_finish**
 * @property string     **$upload_date_start**
 * @property string     **$upload_date_finish**
 * @property string     **$soc_title**
 * @property string     **$soc_description**
 * @property string     **$soc_picture**
 * @property integer    **$user_id** %d
 * @property integer    **$form_id** %d
 * @property integer    **$upload_enable** %d
 * @property string     **$security_type**      DEPRECATED
 * @property string     **$voting_security**
 * @property string     **$voting_security_ext**
 * @property integer    **$voting_max_count**
 * @property string     **$voting_frequency**
 * @property string     **$voting_type**
 * @property integer    **$max_uploads_per_user** %d
 * @property integer    **$status** %d
 * @property integer    **$show_leaders** %d
 * @property string     **$lightbox_theme**
 * @property string     **$upload_theme**
 * @property string     **$timer**
 * @property string     **$sorting**
 * @property integer    **$redirect_after_upload_to** %d
 * @property string     **$moderation_type**
 * @property integer    **$page_id** %d
 * @property integer    **$cover_image** %d
 * @property integer    **$type** %d
 * @property integer    **$winners_count** %d
 * @property string     **$winners_pick** %s

**Competitor params:**

 * @property integer **$id**
 * @property string **$name**                   255 chars
 * @property string **$description**            500 chars
 * @property string **$full_description**       1255 chars
 * @property string **$social_description**     255 chars
 * @property string **$url**
 * @property string **$url_min**
 * @property string **$storage**
 * @property string **$options**                500 chars
 * @property integer **$image_id**
 * @property int    **$contest_id**
 * @property int    **$votes_count**
 * @property int    **$votes_count_fail**
 * @property float  **$votes_average**
 * @property int    **$status**                 0,1,2
 * @property string **$added_date**             #mysql time
 * @property string **$upload_info**            DEPRECATED
 * @property string **$user_email**
 * @property int    **$user_id**
 * @property string **$user_ip**
 * @property int    **$place**
 * @property string **$place_caption**