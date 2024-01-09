# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null,                 |
| email       | string    | not null,                 |
| first_name  | string    | not null,                 |
| last_name   | string    | not null,                 |
| created_at  | datetime  | not null                  |
| updated-at  | datetime  | not null                  |

## `albums`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title       | string    | not null              |
| category    | string    | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

* `userId` references `users` table

## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| albumId       | integer   | not null, foreign key |
| review_text   | string    | not null              |
| rating        | integer   | not null              |
| created_at    | datetime  | not null              |
| updated-at    | datetime  | not null              |

* `userId` references `users` table
* `albumId` references `album` table

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key          |
| albumId       | integer   | foreign key                    |

* `userId` references `users` table
* `albumId` references `album` table