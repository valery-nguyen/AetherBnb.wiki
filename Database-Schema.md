
# Database Schema

## spots

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| name | string | not null |
| lng | float | not null |
| lat | float | not null |
| occupancy | integer | not null |

| created_at  | date  | not null |














## users

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | string  | not null, indexed, unique  |
| email  | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
	
MAYBE
potential notification settings

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## channels

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| title  | string  | not null  |
| is_direct_message  | boolean  | not null  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |


## memberships

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed  |
| channel_id  | integer  | not null, indexed  |
| last_message_id_seen  | integer  |   |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* `user_id` references `users`
* `channel_id` references `channels`
* index on `user_id`
* index on `channel_id`


## messages

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| body  | string  | not null  |
| author_id  | integer  | not null, indexed  |
| channel_id  | integer  | not null, indexed  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

* `author_id` references `users`
* `channel_id` references `channels`
* index on `author_id, unique: true`
* index on `channel_id, unique: true`





