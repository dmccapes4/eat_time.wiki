### `users`

| column name     | data type | description               |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


### `restaurants`

| column name     | data type | description               |
|-----------------|-----------|---------------------------|
| restaurant_id   | integer   | not null, primary key     |
| name            | string    | not null, indexed         |
| address         | string    | not null, indexed, unique |
| state           | string    | not null                  |
| city            | string    | not null, indexed, unique |
| cuisine         | string    | not null, indexed, unique |
| max_capacity    | integer   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### `reservations`

| column name     | data type | description                    |
|-----------------|-----------|--------------------------------|
| reservation_id  | integer   | not null, primary key          |
| user_id         | integer   | not null, primary key, indexed |
| restaurant_id   | integer   | not null, primary key, indexed |
| date            | string    | not null                       |
| time            | string    | not null                       |
| num_people      | integer   | not null                       |

### `reviews`

| column name     | data type | description                    |
|-----------------|-----------|--------------------------------|
| review_id       | integer   | not null, primary key          |
| reservation_id  | integer   | not null, primary key, indexed |
| rating          | integer   | not null                       |
| body            | string    |                                |

### `favorites`

| column name     | data type | description                    |
|-----------------|-----------|--------------------------------|
| favorite_id     | integer   | not null, primary key          |
| user_id         | integer   | not null, primary key, indexed |
| restaurant_id   | integer   | not null, primary key, indexed |

