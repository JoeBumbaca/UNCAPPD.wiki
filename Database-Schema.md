                     users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


                     reviews

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| beer_id     | integer   | not null, indexed     |
| reviewer_id | integer   | not null, indexed     |
| rating      | integer   | not null              |
| body        | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

