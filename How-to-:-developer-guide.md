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

All models are 
ModelContests and ModelCompetitors has some specific methods
