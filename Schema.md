# Database Schema
### `users`

| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
| `email`       |  string           | not null,indexed,unique |
| `username`    |  string           | not null,indexed,unique |
| `image_url`   |  string           | not null |
| `designer`    |  boolean          | not null |
| `password_digest`    |  string    | not null |
| `session_token` |  string         | not null |
| `created_at`  |  datetime         | not null |
| `updated_at`  |  datetime         | not null |

### `pictures`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
| `image_url`   |  string           | not null,indexed |
| `user_id`     |  integer          | not null,indexed |
| `project_id`  |  integer          | not null,indexed |
| `created_at`  |  datetime         | not null |
| `updated_at`  |  datetime         | not null |

* `user_id` references users
* `project_id` references projects
* index on `:image_url, unique: true`


### `projects`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
| `name`        |  string           | not null |
| `state`       |  string           | not null |
| `city`        |  string           | not null |
| `user_id`     |  integer          | not null,indexed |
| `created_at`  |  datetime         | not null |
| `updated_at`  |  datetime         | not null |

* `user_id` references users


### `favorites`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
| `user_id`     |  integer          | not null,indexed |
| `picture_id`  |  integer          | not null,indexed |
| `created_at`  |  datetime         | not null |
| `updated_at`  |  datetime         | not null |

* `user_id` references users
* `picture_id` references pictures

### `tags`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
| `name`        |  string           | not null |
| `created_at`  |  datetime         | not null |
| `updated_at`  |  datetime         | not null |

### `taggings`
| column name   |    data type      |  details |
|---------------|:-----------------:|---------:|
| `id`          |  integer          | not null,primary key |
| `tag_id`      |  integer          | not null,indexed |
| `picture_id`  |  integer          | not null,indexed |
| `created_at`  |  datetime         | not null |
| `updated_at`  |  datetime         | not null |

* `tag_id` references tags
* `picture_id` references pictures