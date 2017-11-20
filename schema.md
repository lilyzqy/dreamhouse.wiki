# Database Schema
### `users`

| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
|---------------|:-----------------:|---------:|
| `email`       |  string           | not null,indexed,unique |
|---------------|:-----------------:|---------:|
| `username`    |  string           | optional |
|---------------|:-----------------:|---------:|
| `liked_picture_id`  |  integer      | optional |
|---------------|:-----------------:|---------:|
| `image_url`   |  string           | optional |
|---------------|:-----------------:|---------:|
| `password_digest`    |  string    | not null |
|---------------|:-----------------:|---------:|
| `session_token` |  string         | not null |
|---------------|:-----------------:|---------:|
| `created_at`  |  datetime         | not null |
|---------------|:-----------------:|---------:|
| `updated_at`  |  datetime         | not null |

### `pictures`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
|---------------|:-----------------:|---------:|
| `image_url`   |  string           | not null |
|---------------|:-----------------:|---------:|
| `user_id`     |  integer          | not null,indexed |
|---------------|:-----------------:|---------:|
| `project_id`  |  integer          | optional,indexed |
|---------------|:-----------------:|---------:|
| `created_at`  |  datetime         | not null |
|---------------|:-----------------:|---------:|
| `updated_at`  |  datetime         | not null |

### `projects`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
|---------------|:-----------------:|---------:|
| `state`       |  string           | not null |
|---------------|:-----------------:|---------:|
| `city`        |  string           | not null |
|---------------|:-----------------:|---------:|
| `user_id`     |  integer          | not null,indexed |
|---------------|:-----------------:|---------:|
| `created_at`  |  datetime         | not null |
|---------------|:-----------------:|---------:|
| `updated_at`  |  datetime         | not null |

### `likes`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
|---------------|:-----------------:|---------:|
| `user_id`     |  integer          | not null,indexed |
|---------------|:-----------------:|---------:|
| `picture_id`  |  integer          | not null,indexed |
|---------------|:-----------------:|---------:|
| `created_at`  |  datetime         | not null |
|---------------|:-----------------:|---------:|
| `updated_at`  |  datetime         | not null |

### `tags`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
|---------------|:-----------------:|---------:|
| `name`        |  string           | not null |
|---------------|:-----------------:|---------:|
| `picture_id`  |  integer          | not null,indexed |
|---------------|:-----------------:|---------:|
| `created_at`  |  datetime         | not null |
|---------------|:-----------------:|---------:|
| `updated_at`  |  datetime         | not null |

* user_id references users
* picture_id references pictures
* project_id references projects
* index on [:project_id, :user_id], unique: true