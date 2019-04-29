
# Database Schema

## spots

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key |
| host_id | integer | not null |
| name | string | not null |
| description | text | not null |
| lng | float | not null |
| lat | float | not null |
| street_address | string | not null |
| city | string | not null |
| state | string | not null |
| zip | integer | not null |
| price | float | not null |
| occupancy | integer | not null |
| created_at  | datetime  | not null |

## images

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| spot_id  | integer  | not null, indexed |
| created_at  | datetime  | not null |

## users

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| handle  | string  | not null, indexed, unique  |
| email  | string  | not null, indexed, unique  |
| password  | string  | not null  |
| description | text | |
| created_at  | datetime  | not null |

## bookings

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed |
| spot_id  | integer  | not null, indexed |
| start_date | date | not null |
| end_date | date | not null |
| created_at  | datetime  | not null |

## reviews

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed |
| spot_id  | integer  | not null, indexed |
| rating | integer | not null |
| body | text | not null |
| title | string | not null |
| created_at  | datetime  | not null |

## messages

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| sender_id  | integer  | not null, indexed |
| receiver_id  | integer  | not null, indexed |
| body | text | not null |
| title | string | not null |
| created_at  | datetime  | not null |
