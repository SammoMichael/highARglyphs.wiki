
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








| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
# Schema
## users
### column name	data type	details
id	integer	not null, primary key
username	string	indexed, unique
email	string	indexed, unique
img_url	string	not null
password_digest	string	not null
session_token	string	not null, indexed, unique
created_at	datetime	not null
updated_at	datetime	not null

decks
### column name	data type	details
id	integer	not null, primary key
title	string	not null
creator_id	integer	not null, indexed, foreign key
created_at	datetime	not null
updated_at	datetime	not null
cards

### column name	data type	details
id	integer	not null, primary key
deck_id	integer	not null, indexed, foreign key
front	text	not null
back	text	not null
created_at	datetime	not null
updated_at	datetime	not null

