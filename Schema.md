### `account`

| Column          | Data Type   | Details             |
| :---            |    :----:   |                 ---:|
| id              | Integer     |not null, primary key|
| first name      | String      |not null             |
| last name       | String      |not null             |
| email           | String      |not null, indexed, unique|
| address         | String      |not null             |
| phone number    | String      |not null             |
| account number  | String      |not null             |
| pattern day trade protection  | Boolean | not null, default false|   
| password digest | String      |not null             |
| session token   | String      |not null, indexed, unique|

* indexed on email, unique true
* indexed on session token, unique true