## `Users`

| column name      | data type | details                  |
| -----------------|-----------|--------------------------|
| `id `            | integer   |not null, primary key     |
| `username`       | string    |not null, indexed, unique |
| `email`          | string    |not null, indexed, unique |
| `image_url`      | string    |not null                  |
| `password digest`| string    |not null, indexed, unique |
| `session token`  | string    |not null, indexed, unique |
| `created at`     | datetime  |not null                  |
| `updated at`     | datetime  |not null                  | 
 