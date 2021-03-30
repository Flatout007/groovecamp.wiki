# users

| **column**        | data type | details                                |   |   |
|-------------------|-----------|----------------------------------------|---|---|
| `id`              | integer   | not null                               |   |   |
| `username`        | string    | not null, unique: true, presence: true |   |   |
| `password`        | string    | not null, presence: true               |   |   |
| `password_digest` | string    | not null, presence: true               |   |   |
| `session_token`   | string    | not null, presence: true               |   |   |
- index on username, unique: true
- index on session_token, unique: true

# albums

| **columns**   | data type | details                      |   |   |
|---------------|-----------|------------------------------|---|---|
| `title`       | string    | null: false, presence: true  |   |   |
| `new_release` | boolean   | inclusion in:{[true, false]} |   |   |
| `duration`           | string    | presence: true               |   |   |
| `genre`       | string    | presence: true               |   |   |
| `artist_id`   | integer   | presence: true               |   |   |
| `song_id`     | integer   | presence: true               |   |   |
|`user_albums_id`| integer | presence: true             |   |   |

# songs
| **columns**       | data type | details                      |   |   |
|-------------------|-----------|------------------------------|---|---|
| `title`           | string    | null: false, presence: true  |   |   |
| `new_release`     | boolean   | inclusion in:{[true, false]} |   |   |
| `release_date`    | date      | presence: true               |   |   |
| `duration`           | string    | presence: true               |   |   |
| `genre`           | string    | presence: true               |   |   |
| `album_id`        | integer   | presence: true               |   |   |
| `artist_id`       | integer   | prescence: true              |   |   |
| `user_songs_id`   | integer   | presence: true               |   |   |

# artist
| **columns**       | data type | details                      |   |   |
|-------------------|-----------|------------------------------|---|---|
| `name`           | string    | null: false, presence: true, unique  |   |   |
| `genre`           | string    | presence: true               |   |   |
| `bio`        | text   | presence: true               |   |   |
| `artist_album_id: integer`       | integer   | prescence: true              |   |   |
| `artist_song_id`   | integer   | presence: true               |   |   |
