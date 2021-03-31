# users

| **columns**        | data type | details                                |   |   |
|-------------------|-----------|----------------------------------------|---|---|
| `username`        | string    | not null, unique: true, presence: true |   |   |
| `password_digest` | string    | not null, presence: true               |   |   |
| `session_token`   | string    | not null, presence: true               |   |   |
| `artist_check`   | boolean    | not null, presence: true               |   |   |

- index on username, unique: true
- index on session_token, unique: true

# albums

| **columns**   | data type | details                      |   |   |
|---------------|-----------|------------------------------|---|---|
| `title`       | string    | null: false, presence: true  |   |   |
| `duration`           | string    | presence: true               |   |   |
| `release_date`    | date      | presence: true               |   |   |
| `genre`       | string    | presence: true               |   |   |
| `artist_id`   | integer   | presence: true               |   |   |
| `song_id`     | integer   | presence: true               |   |   |


- artist_id references artist
- song_id references songs


# songs
| **columns**       | data type | details                      |   |   |
|-------------------|-----------|------------------------------|---|---|
| `title`           | string    | null: false, presence: true  |   |   |
| `release_date`    | date      | presence: true               |   |   |
| `duration`           | string    | presence: true               |   |   |
| `genre`           | string    | presence: true               |   |   |
| `album_id`        | integer   | presence: true               |   |   |
| `artist_id`       | integer   | prescence: true              |   |   |

- artist_id references artist
- album_id references albums



