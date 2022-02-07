## Users
| Columns        | datatype  | details              |
|----------------|-----------|----------------------|
| id             | int       | not null,primary key |
| username       | varchar   | not null, unique     |
| email          | varchar   | not null, unique     |
| hashedPassword | varchar   | not null             |
| created_at     | timestamp | not null             |
| updated_at     | timestamp | not null             |

## Notebooks
| Columns    | datatype  | details              |
|------------|-----------|----------------------|
| id         | int       | not null,primary key |
| title      | varchar   | not null             |
| user_id    | int       | not null, FK         |
| created_at | timestamp | not null             |
| updated_at | timestamp | not null             |

## Notes
| Columns     | datatype  | details              |
|-------------|-----------|----------------------|
| id          | int       | not null,primary key |
| title       | varchar   | not null             |
| content     | text      | not null             |
| user_id     | int       | not null, FK         |
| notebook_id | int       | not null, FK         |
| created_at  | timestamp | not null             |
| updated_at  | timestamp | not null             |