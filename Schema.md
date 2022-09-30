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
