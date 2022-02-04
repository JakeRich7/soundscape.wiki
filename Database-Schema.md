## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| userName  | string  | not null |
| email  | string | not null, unique |
| password  | string  | not null |
| hashedPassword | string | not null |

## `songs`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| user_id | integer | not null, foreign key |
| url | string | not null |
| title | string | not null |
| liked | boolean | not null |

## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| user_id | integer | not null, foreign key |
| song_id | integer | not null |
| body | text | not null |