## **`Users`**

| **column name**  | **data type** | **details**|
| ---------------- |-------------  | ----------|
| `id`             | integer       | not null, primary key     |
| `username`       | string        |   not null, indexed, unique     |
| `email`          | string        |    not null, indexed, unique     |
| `password_digest`| string        | not null      |
| `session_token`  | string        |   not null, indexed, unique      |
| `created_at`     | datetime      |    not null      |
| `updated_at`     | datetime      |    not null      |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## **`Posts`**
| **column name**  | **data type** | **details**|
| ---------------- |-------------  | ----------|
| `id`             | integer       | not null, primary key     |
| `type`           | string        |   not null     |
| `title`           | string           |        |
| `body`           | string           |        |
| `author_id`.       | integer       |    not null, indexed, foreign key     |
| `created_at`     | datetime      |    not null      |
| `updated_at`     | datetime      |    not null      |

* `author_id` references `users`
* index on `author_id`

## **`Likes`**

| **column name**  | **data type** | **details**|
| ---------------- |-------------  | ----------|
| `id`             | integer       | not null, primary key     |
| `post_id`        | string        |   not null, indexed, foreign key     |
| `user_id`.     | integer       |    not null, indexed, foreign key     |
| `created_at`     | datetime      |    not null      |
| `updated_at`     | datetime      |    not null      |

* `user_id` references `users` table
* `post_id` references `posts` table
* index on `[:user_id, :posts_id], unique: true`

## **`Followings`**

| **column name**  | **data type** | **details**|
| ---------------- |-------------  | ----------|
| `id`             | integer       | not null, primary key     |
| `user_id`        | integer       |   not null, indexed, foreign key     |
| `followed_user_id`| integer      |    not null, indexed, foreign key     |
| `created_at`     | datetime      |    not null      |
| `updated_at`     | datetime      |    not null      |

* `user_id` references `users` table
* `followed_user_id` references `users` table
* index on `[:user_id, :followed_user_id], unique: true` 


