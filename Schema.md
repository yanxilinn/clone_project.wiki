## Users
|Column   | Type  |   |
|---|---|---|
| id  | integar  | not null, primary key  |
| email  | string  |  not null |
| first_name  |  string |  not null |
|  last_name |  string |  not null |
| password_digest  | string  | not null  |
| session_token  | string  | not null, unique  |

## Trails 

|  Column | Type  |   |
|---|---|---|
|  id | integar  | not null, primary key  |
|  name |  string |  not null |
|  detail |  text |  not null |
| country  | string  |  not null |
| city  | string  |  not null |
| photo_id  | integar  |  not null |
|  park_id | integar  |  not null, foreign key |

## Reviews
|  Column | Type  |   |
|---|---|---|
|  id | integar  | not null, primary key  |
|user_id|integar|not null, foreign key|
|trail_id|integar|not null, foreign key|
|review|text|not null|

## Parks

|  Column | Type  |   |
|---|---|---|
|  id | integar  | not null, primary key  |
| name  | string  |  not null |
| contact  |  string |  not null |
|  detail |  text |  not null |
| country  | string  |  not null |
|  city | string  |  not null |
|  trail_id |  integar |  not null, foreign key |

## Photos

|  Column | Type  |   |
|---|---|---|
|  id | integar  | not null, primary key  |
|trail_id|integer|not null, foreign key|
|user_id|integer|not null, foreign key|
|photo|string|not null|


