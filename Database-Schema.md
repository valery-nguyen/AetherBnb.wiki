
# Database Schema

## spots

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| host_id | integer | not null |
| name | string | not null |
| description | text | not null |
| img_url | string | not null |
| lng | float | not null |
| lat | float | not null |
| street_address | string | not null |
| city | string | not null |
| state | string | not null |
| zip | integer | not null |
| price | float | not null |
| occupancy | integer | not null |
| date  | date  | not null |

## users

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| handle  | string  | not null, indexed, unique  |
| email  | string  | not null, indexed, unique  |
| password  | string  | not null  |
| date  | date  | not null  |

## bookings

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed |
| spot_id  | integer  | not null, indexed |
| start_date | date | not null |
| end_date | date | not null |
| date  | date  | not null  |

## reviews

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed |
| spot_id  | integer  | not null, indexed |
| rating | integer | not null |
| body | text | not null |
| title | string | not null |
| date  | date  | not null  |

## messages

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| sender_id  | integer  | not null, indexed |
| receiver_id  | integer  | not null, indexed |
| body | text | not null |
| title | string | not null |
| date  | date  | not null  |

## profiles

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed |
| description | text |  |
| date  | date  | not null  |






	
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





