Database Schema

Users:
|   `Column Name`   | Data Type |          Details          |
|:-----------------:|:---------:|:-------------------------:|
|        `id`       |  integer  |   not null, primary key   |
|     `username`    |   string  | not null, indexed, unique |
|      `email`      |   string  | not null, indexed, unique |
| `password_digest` |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
|    `created_at`   |  datetime |          not null         |
|    `updated_at`   |  datetime |          not null         |

Photos: 
| `Column Name` | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `img_url`     | string    | not null, unique               |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `tag_id`      | integer   | not null, indexed, foreign key |
| `album_id`    | integer   | not null, indexed, foreign key |
| `description` | string    |                                |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |


Albums:
| `Column Name` | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `description` | string    | not null                       |
| `owner_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

Tags:
| `Column Name` | Data Type | Details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `tag_name`    | string    | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |