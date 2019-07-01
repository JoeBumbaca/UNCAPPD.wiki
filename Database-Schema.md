##                  `users` 

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

##               `reviews`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `beer_id`     | integer   | not null, indexed, foreign key |
| `reviewer_id` | integer   | not null, indexed, foreign key |
| `rating`      | integer   | not null              |
| `body`        | text      | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `beer_id` references `beers`
* index on `beer_id, unique: true`
* `reviewer_i`d references `users`
* index on `reviewer_id` 


##                `beers`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed, unique |
| `style`       | string    | not null                  |
| `abv`         | float     | not null                  |
| `avg_rating`  | integer   | not null                  |
| `description` | text      | not null                  |
| `reviewer_ids` | integer  |                           |
| `review_ids`   | integer  | indexed, foreign key      |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* `reviewer_ids` references `users`
* index on `name, unique: true`
* `review_id` references `reviews`
* indexed on `review_id`


##                `toasts`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `review_id`   | integer   | not null, indexed, foreign key         |
| `toaster_id`  | integer   | not null, indexed, unique, foreign key |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* `review_id` references `reviews`
* `toaster_id` references `users`
* index on `[:review_id, :toaster_id], unique: true`