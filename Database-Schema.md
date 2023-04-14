# Postgres Database Schema

## `users`

| **column name**    | **date type** | **details**            |   |
|-----------------|-----------|---------------------------|---|
| `id`            | bigint    | not null, primary key     |   |
| username        | string    | not null, indexed, unique |   |
| email           | string    | not null, indexed, unique |   |
| password_digest | string    | not null                  |   |
| session_token   | string    | not null, indexed, unique |   |
| created_at      | datetime  | not null                  |   |
| updated_at      | datetime  | not null                  |   |