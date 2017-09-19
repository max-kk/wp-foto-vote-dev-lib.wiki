## Working with plguin Database

Plugin use custom tables for save all common data types: contests, competitors, meta, votes, forms, subscribers.
Primary reason - to make plugin faster and data structure easier (withtout using a lot meta fields).
Of course this imposes some limits (unlike using register_post_type & wp_posts table), but I think you will be happy to work with it.

### ORM

Plugin have simple inbuild ORM that allows easily getting data from database.
Each data type has his own model: 
* contests: **ModelContests**
* competitors: **ModelCompetitors**
* meta: **ModelMeta**
* votes: **ModelVotes**
* forms: **ModelForms**
* subscribers: **ModelSubscribers**

All models are inherited from class FvQuery that provides all common features.
Additional ModelContests and ModelCompetitors has some specific methods related with this data types.

### ORM Examples

Let's look into some examples:

Get 10 top voted contest entries:
    `
    $winners_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->set_sort_by_type( 'popular' )
      ->limit( 10 )
      ->find();
    `

Get contest winners:
    `
    $winners_query = ModelCompetitors::query()
      ->where_all( array('contest_id'=> $contest->id, 'status'=> ST_PUBLISHED) )
      ->where_custom('place', 'IS NOT NULL')
      ->limit( get_option('fotov-leaders-count', 3) )
      ->sort_by('place', 'ASC')
      ->find();
    `

Get one competitor by ID:

    `
    $competitor = ModelCompetitors::query()->findByPK( 1 );
    `
or
    `
    $competitor = new FV_Competitor( 1, true );   // second param "true" means that we try to get Cached version, if it was fetched before
    `

