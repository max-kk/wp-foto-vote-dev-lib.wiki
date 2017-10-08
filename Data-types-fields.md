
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

## Examples

Echo Contest caption

```php
echo $contest->name;
```

Echo Contest ID

```php
echo $contest->id;
```