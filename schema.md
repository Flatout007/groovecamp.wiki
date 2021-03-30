# users

| **column**        | data type | details                                |   |   |
|-------------------|-----------|----------------------------------------|---|---|
| `id`              | integer   | not null                               |   |   |
| `username`        | string    | not null, unique: true, presence: true |   |   |
| `password`        | string    | not null, presence: true               |   |   |
| `password_digest` | string    | not null, presence: true               |   |   |
| `session_token`   | string    | not null, presence: true               |   |   |