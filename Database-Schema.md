# Database Schema
## `users`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | int       | not null, primary key |
| firstName      | varchar   | not null              |
| lastName       | varchar   | not null              |
| email          | varchar   | not null, unique      |
| username       | varchar   | not null, unique      |
| hashedPassword | varchar   | not null              |


## `lists`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | varchar   | not null              |
| userId      | int       | not null, foreign key |
* `userId` references `users` table


## `tasks`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | int       | not null, primary key |
| name        | varchar   | not null              |
| due         | date      |                       |
| complete    | boolean   | not null              |
| listId      | int       | not null, foreign key |
| description | text      |                       |
* `listId` references `lists` table