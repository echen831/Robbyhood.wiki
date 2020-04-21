### `account`

| Column          | Data Type   | Details             |
| :---            |    :----:   |                 ---:|
| id              | Integer     |not null, primary key|
| first_name      | String      |not null             |
| last_name       | String      |not null             |
| email           | String      |not null, indexed, unique|
| address         | String      |not null             |
| phone_number    | String      |not null             |
| account_number  | String      |not null             |
| employment      | String      |not null             |
| marital_status  | String      |                     |
| dependents      | String      |                     |
| pattern_day_trade_protection  | Boolean | not null, default false|   
| password_digest | String      |not null             |
| session_token   | String      |not null, indexed, unique|
| created_at      | Datetime    |not null             |
| updated_at      | String      |not null             |


* indexed on email, unique true
* indexed on session token, unique true