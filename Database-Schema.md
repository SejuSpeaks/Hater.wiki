
<img width="769" alt="Screenshot 2024-01-10 at 6 01 44 PM" src="https://github.com/SejuSpeaks/Hater/assets/126830141/083b7f00-c1fb-4b9a-bca0-a5f0f68585c9">


# **Database Schema**

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| username    | string    | not null                  |
| email       | string    | not null                  |
| first_name  | string    | not null                  |
| last_name   | string    | not null                  |
| password    | string    | not null                  |
| created_at  | date      | not null                  |
| updated_at  | date      | not null                  |

## `albums`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| userId      | integer   | not null, foreign key |
| title       | string    | not null              |
| genre       | string    | not null              |
| description | string    | not null              |
| release_date| date      | not null              |
| image_url   | string    | not null              |
| created_at  | date      | not null              |
| updated_at  | date      | not null              |

* `userId` references `users` table

## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| albumId       | integer   | not null, foreign key |
| review_text   | string    | not null              |
| rating        | integer   | not null              |
| created_at    | date      | not null              |
| updated_at    | date      | not null              |

* `userId` references `users` table
* `albumId` references `album` table

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| userId        | integer   | not null, foreign key          |
| albumId       | integer   | foreign key                    |
| created_at    | date      | not null                       |
| updated_at    | date      | not null                       |

* `userId` references `users` table
* `albumId` references `album` table