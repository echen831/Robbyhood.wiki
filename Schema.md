### `account`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, primary key|
| `email`           | string      |not null, indexed, unique|
| `password_digest` | string      |not null             |
| `session_token`   | string      |not null, indexed, unique|
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |


* indexed on `email`, unique true
* indexed on `session_token`, unique true

### `personal information`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `user_id`         | integer     |not null, foreign_key|
| `first_name`      | string      |not null             |
| `last_name`       | string      |not null             |
| `address`         | string      |not null             |
| `phone_number`    | string      |not null             |
| `account_number`  | string      |not null             |
| `pattern_day_trade_protection`  | boolean | not null, default false|  
| `employment`      | string      |not null             |
| `marital_status`  | string      |                     |
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`

### `dependant`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, indexed    |
| `user_id`         | integer     |not null, foreign_key|
| `first_name`      | string      |not null             |
| `last_name`       | string      |not null             |
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`

### `beneficiary`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, indexed    |
| `user_id`         | integer     |not null, foreign_key|
| `first_name`      | string      |not null             |
| `last_name`       | string      |not null             |
| `address`         | string      |not null             |
| `phone_number`    | string      |not null             |
| `email`           | string      |not null             |
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`

