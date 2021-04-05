# users

| **columns**        | data type | details                                |   |   |
|-------------------|-----------|----------------------------------------|---|---|
| `id`        | integer    | not null, primary key |   |   |
| `username`        | string    | not null, indexed, unique |   |   |
| `password_digest` | string    | not null               |   |   |
| `session_token`   | string    | not null, indexed, unique               |   |   |
| `blue_check`   | boolean    | not null               |   |   |

- index on username, unique: true
- index on session_token, unique: true

# albums

| **columns**   | data type | details                      |   |   |
|---------------|-----------|------------------------------|---|---|
| `id`        | integer    | not null, primary key |   |   |
| `title`       | string    | not null  |   |   |
| `duration`           | string    | not null              |   |   |
| `release`    | date      | not null              |   |   |
| `genre`       | string    | not null            |   |   |
| `artist_id`   | integer   | presence: true, foreign key               |   |   |



- artist_id references user
- song_id references songs


# songs
| **columns**       | data type | details                      |   |   |
|-------------------|-----------|------------------------------|---|---|
| `title`           | string    | not null|   |   |
| `release`    | date     | not null              |   |   |
| `duration`           | string    |                |   |   |
| `genre`           | string    | not null              |   |   |
| `album_id`        | integer   |  not null, foreign key             |   |   |
| `artist_id`       | integer   |   not null, foreign key         |   |   |

- artist_id references user
- album_id references albums



