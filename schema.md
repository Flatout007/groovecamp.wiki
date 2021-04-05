# users

| **columns**        | data type | details                                |   |   |
|-------------------|-----------|----------------------------------------|---|---|
| `id`        | integer    | not null, primary key |   |   |
| `username`        | string    | not null, indexed, unique |   |   |
| `password_digest` | string    | not null               |   |   |
| `session_token`   | string    | not null, indexed, unique               |   |   |
| `blue_check`   | boolean    | not null               |   |   |
| `created_at`   | datetime   | not null               |   |   |
| `updated_at`   | datetime   | not null               |   |   |


- indexed on username, unique: true
- indexed on session_token, unique: true

# albums

| **columns**   | data type | details                      |   |   |
|---------------|-----------|------------------------------|---|---|
| `id`        | integer    | not null, primary key |   |   |
| `title`       | string    | not null  |   |   |
| `duration`           | string    | not null              |   |   |
| `release`    | date      | not null              |   |   |
| `genre`       | string    | not null            |   |   |
| `artist_id`   | integer   | null false, indexed, foreign key               |   |   |
| `song_ids`   | array of integers   | null false, indexed, foreign key               |   |   |
| `created_at`   | datetime   | not null               |   |   |
| `updated_at`   | datetime   | not null               |   |   |



- indexed on artist_id, references user
- indexed on song_ids, references songs


# songs
| **columns**       | data type | details                      |   |   |
|-------------------|-----------|------------------------------|---|---|
| `id`        | integer    | not null, primary key |   |   |
| `title`           | string    | not null|   |   |
| `release`    | date     | not null              |   |   |
| `duration`           | string    |    not null             |   |   |
| `genre`           | string    | not null              |   |   |
| `album_id`        | integer   |  not null, indexed, foreign key             |   |   |
| `artist_id`       | integer   |   not null, indexed, foreign key         |   |   |
| `created_at`   | datetime   | not null               |   |   |
| `updated_at`   | datetime   | not null               |   |   |

- indexed on artist_id, references user
- indexed on album_id, references albums



