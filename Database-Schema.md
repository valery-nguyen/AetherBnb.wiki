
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

## images

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| spot_id  | integer  | not null, indexed |
| img_url  | string  | not null, |

## users

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| handle  | string  | not null, indexed, unique  |
| email  | string  | not null, indexed, unique  |
| password  | string  | not null  |
| description | text | |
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

