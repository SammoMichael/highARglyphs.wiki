
## Users

| column name     | data type     |details                        |
| -------------   |:-------------:| ----------------------------: |
| id              | integer       | not null, primary key         |
| username        | string        | not null, indexed             |
| email           | string        | not null, indexed, unique     |
| password_digest | string        | not null                      |
| session_token   | string        | not null, indexed, unique     |
|created_at       | datetime      | not null                      |
| updated_at      | datetime      | not null                      |
* index on `username, unique: true`
* index on `session_token, unique: true`

## Decks

| column name     | data type     |details                         |
| -------------   |:-------------:| -----------------------------: |
| id              | integer       | not null, primary key          |
| title           | string        | not null, indexed, foreign key |
| creator_id      | string        | not null, indexed, unique      |
| created_at      | string        | not null                       |
| updated_at      | string        | not null, indexed, unique      |

* `creator_id` references `users`
* index on `creator_id`

## Cards

| column name     | data type     |details                         |
| -------------   |:-------------:| -----------------------------: |
| id              | integer       | not null, primary key          |
| deck_id         | string        | not null, indexed, foreign key |
| front           | string        | not null                       |
| back            | string        | not null                       |
| created_at      | datetime      | not null                       |
| updated_at      | datetime      | not null                       |
* `deck_id` references `decks`
* index on `deck_id`
