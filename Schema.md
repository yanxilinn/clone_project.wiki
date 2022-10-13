## `users`
|Column Name |Data Type |Details                 |
|------------|----------|------------------------|
|`id`          | integer  |not null, primary key    |
|`email`       | string   |not null, indexed,unique |
|`first_name`  | string   |not null                |
|`last_name`   | string   |not null                |
|`bio`         | text     |                        |
|`password_digest`|string |not null                |
|`session_token`  |string | not null, indexed, unique|
|`created_at`  |datetime  |not null                |
|`updated_at`  |datetime  |not null                |
* index on `email, unique:true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_many photos`
   
## `trails` 
|Column Name | Data Type | Details|
|----------- | --------- | -------|
|`id `         | integer   | not null, primary key|
|`t_name`      | string    | not null, indexed    |
|`length`      | integer   | not null            |
|`longitude`     | float  | not null            |
|`latitude`      | float  | not null            |
|`difficulty_level` | string | not null|
|`elevation_gain`  | integer| not null|
|`estimated_time `  | string | not null|
|`description `     | text   | not null|
|`country`          | string | not null|
|`city  `           | string | not null|
|`park_id `         | integer| not null, foreign key|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|
* `belongs_to park`
* `has_many phtots`
* `has_many tags through trail_tags`
* index on `t_name, unique: true`
* index on `park_id, unique: true`


## `reviews`
|Column Name | Data Type | Details|
|----------- | --------- | -------|
|`id` | integer | not null, primary key|
|`user_id` | integer | not null, indexed, foreign key|
|`trail_id` | integer | not null, indexed, foreign key|
|`photo_id` | integer | not null|
|`rating` | integer | not null|
|`description` | text | not null|
|`tag` | string | not null|
|`date_hiked` | date | not null|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|
* `user_id` references `users`
* `trail_id` references `trails`
* index on `[:trail_id, :user_id], unique:true`
* index on `:photo_id, unique: true`
* `belongs_to trail`
* `belongs_to user`
* `has_many photos`


## `parks`
|Column Name | Data Type | Details|
|----------- | --------- | -------|
|`id` | integer | not null, primary key|
|`p_name` | string | not null, indexed|
|`acreage`| integer| not null|
|`contact`| string | not null|
|`description` | text | not null|
|`country` | string | not null|
|`state`   | string | not null|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|
* `has_many trials`
* `has_many reviews through trails`
* `has_many photos through trails`
* index on `p_name, unique: true`



## `photos`
|Column Name | Data Type | Details|
|----------- | --------- | -------|
|`id` | integer | not null, primary key|
|`trail_id` | integer | not null, indexed, foreign key|
|`user_id` | integer | not null, indexed, foreign key|
|`address` | string | not null, indexed, foreign key|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|
* `belongs_to trails`
* `belongs_to user`

## `tags`
|Column Name | Data Type | Details|
|----------- | --------- | -------|
|`id` | integer | not null, primary key|
|`description` | string   | not null|
|`created_at`  | datetime | not null|
|`updated_at`  | datetime | not null|
* `belongs_to trail through trail_tags`

## `trail_tags`
|Column Name | Data Type | Details|
|----------- | --------- | -------|
|`id` | integer | not null, primary key|
|`tag_id`   | integer | not null, indexed, foreign key|
|`trail_id` | integer | not null, indexed, foreign key|
|`created_at` | datetime | not null|
|`updated_at` | datetime | not null|





