## `users`

| column name      | data type  | details                  |
| -----------------|------------|--------------------------|
| `id `            | integer    |not null, primary key     |
| `username`       | string     |not null, indexed, unique |
| `email`          | string     |not null, indexed, unique |
| `image_url`      | string     |not null                  |
| `password_digest`| string     |not null                  |
| `session_token`  | string     |not null, indexed, unique |
| `created_at`     | datetime   |not null                  |
| `updated_at`     | datetime   |not null                  | 

***

## `tracks`

| column name      | data type  | details                  |
| -----------------|------------|--------------------------|
| `id `            | integer    |not null, primary key     |
| `mp4_data `      | bit varying|not null, primary key     |
| `title`          | string     |not null, indexed         |
| `description`    | string     |                          |
| `user_id`        | integer    |not null, indexed         |
| `playlist_id`    | integer    |indexed                   |
| `playlist_ord`   | integer    |                          |
| `created_at`     | datetime   |not null                  |
| `updated_at`     | datetime   |not null                  | 

## `playlists`

| column name      | data type  | details                  |
| -----------------|------------|--------------------------|
| `id `            | integer    |not null, primary key     |
| `title`          | string     |not null, indexed         |
| `description`    | string     |                          |
| `image_url`      | string     |not null                  |
| `user_id`        | integer    |not null, indexed         |
| `created_at`     | datetime   |not null                  |
| `updated_at`     | datetime   |not null                  |
 