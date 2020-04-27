### `users`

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

### `personal_information`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, primary key|
| `user_id`         | integer     |not null, foreign_key|
| `first_name`      | string      |not null             |
| `last_name`       | string      |not null             |
| `address`         | string      |not null             |
| `phone_number`    | string      |not null             |
| `account_number`  | string      |not null             |
| `pattern_day_trade_protection`  | boolean | not null, default false| 
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`

### `investment_profile`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `user_id`         | integer     |not null, foreign_key|
| `employment`      | string      |not null             |
| `marital_status`  | string      |                     |
| `dependents`      | integer     |                     |
| `liquid`          | string      |not null             |
| `net_worth`       | string      |not null             |
| `yearly_income`   | string      |not null             |
| `goal`            | string      |not null             |
| `timeline`        | string      |not null             |
| `experience`      | string      |not null             |
| `risk_tolerance`  | string      |not null             |
| `liquidity`       | string      |not null             |
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`


### `bank`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, indexed    |
| `user_id`         | integer     |not null, foreign_key|
| `account_type`    | string      |not null             |
| `router_number`   | string      |not null             |
| `account_number`  | string      |not null             |
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`

### `stocks`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, indexed    |
| `user_id`         | integer     |not null, foreign_key|
| `name`            | string      |not null, unique     |
| `symbol`          | string      |not null             |
| `price`           | integer     |not null             |
| `average_cost`    | integer     |not null             |
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* indexed on `user_id`

### `shares`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, indexed    |
| `user_id`         | integer     |not null, foreign_key|
| `stock_id`        | integer     |not null, foreign_key|
| `shares`          | integer     |not null             |
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |


* `user_id` references `users`
* `stock_id` references `stocks`
* indexed on `[:stock_id,:user_id], unique: true`

### `watchlist`

| Column            | Data Type   | Details             |
| :---              |    :----:   |                 ---:|
| `id`              | integer     |not null, indexed    |
| `user_id`         | integer     |not null, foreign_key|
| `stock_id`        | integer     |not null, foreign_key|
| `created_at`      | datetime    |not null             |
| `updated_at`      | datetime    |not null             |

* `user_id` references `users`
* `stock_id` references `stocks`
* indexed on `[:stock_id,:user_id], unique: true`
