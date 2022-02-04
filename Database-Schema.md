# Database Schema
## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| firstName  | string  | not null |
| lastName  | string  | not null |
| email  | string | not null, unique |
| password  | string  | not null |