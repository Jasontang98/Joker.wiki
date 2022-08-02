![drawSQL-export-2022-08-02_09_26](https://user-images.githubusercontent.com/96891670/182425627-5b81a6d6-71a8-42f4-ab05-413fabb9ce8b.png)

## Users
| column name     | data type | detail                |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| display_name    | string    | not null, unique      |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| hashed_password | binary    | not null              |
| bio             | string    |                       |
| header          | string    |                       |
| prof_pic_url    | string    |                       |
| location        | string    |                       |
| birthday        | string    |                       |
| joined          | timestamp |                       |
| created_at      | timestamp | not null              |
| updated_at      | timestamp | not null              |

## Jokes
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| content     | string    |                       |
| image_url   | string    |                       |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |
* `user_id` references `Users` table

## Comments
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| joke_id     | integer   | not null, foreign key |
| content     | string    |                       |
| image_url   | string    |                       |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |
* `user_id` references `Users` table
* `joke_id` references `Jokes` table

## Messages
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| sender_id   | integer   | not null, foreign key |
| receiver_id | integer   | not null, foreign key |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |
* `sender_id` references `Users` table
* `receiver_id` references `Users` table

## Follows
| column name | data type | detail                |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| follower_id | integer   | not null, foreign key |
| followed_id | integer   | not null, foreign key |
| created_at  | timestamp | not null              |
| updated_at  | timestamp | not null              |
* `follower_id` references `Users` table
* `followed_id` references `Users` table
