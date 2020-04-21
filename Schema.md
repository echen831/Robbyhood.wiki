### `account`

| Column          | Data Type   | Details             |
| :---            |    :----:   |                 ---:|
| id              | Integer     |not null, primary key|
| email           | String      |not null, indexed, unique|
| pattern_day_trade_protection  | Boolean | not null, default false|   
| password_digest | String      |not null             |
| session_token   | String      |not null, indexed, unique|
| created_at      | Datetime    |not null             |
| updated_at      | String      |not null             |


* indexed on `email`, unique true
* indexed on `session_token`, unique true

### `personal information`

| Column          | Data Type   | Details             |
| :---            |    :----:   |                 ---:|
| user_id         | Integer     |not null, foreign key|
| first_name      | String      |not null             |
| last_name       | String      |not null             |
| address         | String      |not null             |
| phone_number    | String      |not null             |
| account_number  | String      |not null             |
| employment      | String      |not null             |
| marital_status  | String      |                     |
| dependents      | String      |                     |
| created_at      | datetime    |not null             |
| updated_at      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`
