![asdf](https://i.imgur.com/fFuJujp.png)

##Users

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| email         | string   | not null unique|
| username      | string   | not null unique|
| hashedPassword| string   | not null|

##User Information

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| user_id        | integer  | fk, not null|
| first_name    | string    | not null    |
| last_name     | string    | not null    |
| email         | string   | not null unique|
| phone         | integer   | 
| username      | string  | fk, not null|
| address       | string    |             |
| city          | string    |             |
| state         | string    |             |
| zip_code      | integer   |             |

