## users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| birthday        | date      | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many spots and bookings

## spots

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| spot_name   | string    | not null, indexed, unique      |
| location    | string    | not null, indexed              |
| owner_id    | string    | not null, indexed, foreign_key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* owner_id references users
* index on owner_id
* belongs_to owner_id
* has_many bookings
* has_many reviews

## bookings

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| spot_id     | integer   | not null, indexed, foreign_key |
| user_id     | string    | not null, indexed, foreign_key |
| check_in    | date      | not null                       |
| check_out   | date      | not null                       |
| edit        | date      |                                |
| cancel      | boolean   |                                |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* has_many reviews
* belongs_to users

## reviews

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | string    | not null, indexed, foreign_key |
| body        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* belongs_to user (author)
* belongs_to spot 