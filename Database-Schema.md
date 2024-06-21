![asdf](https://i.imgur.com/fFuJujp.png)

# Users

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| email         | string   | not null unique|
| username      | string   | not null unique|
| hashedPassword| string   | not null|

# User Information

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

# Items

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| name          | string    | not null      |
| size          | string    | not null      |
| color         | string    | not null      |
| price         | double    | not null      |
| category      | string    | not null      |
| gender        | string    | not null      |

# Stock
| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| item_id       | integer   | not null      |
| quantity      | integer   | not null      |

# Orders

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| user_id       | integer   | not null      |
| order_number  | integer   | pk, not null  |
| customer_fname| string    | not null      |
| customer_lname| string    | not null      |
| customer_email| double    | not null      |
| customer_phone| integer   |               |
| registered    | bool      | not null      |

# Favorites

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   |               |
| user_id       | integer   | not null      |
| item_id       | integer   | not null      |

# Reviews

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| user_id       | integer   | not null      |
| item_id       | integer   | not null      |
| comment       | string    | not null      |
| image         | string    |               |
| stars         | integer   | not null      |
| registered    | bool      | not null      |

