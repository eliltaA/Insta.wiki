# `users`
| Column Name       | Data Type | Details                |
|-------------------|-----------|------------------------|
| `id`              | bigint    | not null, primary key  |
| `username`        | string    | not null, index unique |
| `name`            | string    | optional               |
| `email`           | string    | not null, index unique |
| `bio`             | text      | optional               |
| `session_token`   | string    | not null, index unique |
| `password_digest` | string    | not null               |
| `created_at`      | datetime  | not null               |
| `updated_at`      | datetime  | not null               |

# `followings`
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followee_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

# `posts`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `author_id`  | integer   | not null, indexed, foreign key |
| `caption`    | text      | optional                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

# `likes`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `comment_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

# `comments`
| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `comment`    | text      | not null                       |
| `user_id`    | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
