## `users`

| column name      | data type  | details                  |
| -----------------|------------|--------------------------|
| `id `            | integer    |not null, primary key     |
| `username`       | string     |not null, indexed, unique |
| `email`          | string     |not null, indexed, unique |
| `image_url`      | string     |not null                  |
| `password digest`| string     |not null                  |
| `session token`  | string     |not null, indexed, unique |
| `created at`     | datetime   |not null                  |
| `updated at`     | datetime   |not null                  | 


## `tracks`

| column name      | data type  | details                  |
| -----------------|------------|--------------------------|
| `id `            | integer    |not null, primary key     |
| `mp4 data `      | bit varying|not null, primary key     |
| `title`          | string     |not null, indexed         |
| `description`    | string     |                          |
| `user_id`        | integer    |not null, indexed         |
| `playlist_id`    | integer    |indexed                   |
| `playlist_ord`   | integer    |                          |
| `created at`     | datetime   |not null                  |
| `updated at`     | datetime   |not null                  | 

## `playlists`

| column name      | data type  | details                  |
| -----------------|------------|--------------------------|
| `id `            | integer    |not null, primary key     |
| `title`          | string     |not null, indexed         |
| `description`    | string     |                          |
| `image_url`      | string     |not null                  |
| `user_id`        | integer    |not null, indexed         |
| `created at`     | datetime   |not null                  |
| `updated at`     | datetime   |not null                  |
 