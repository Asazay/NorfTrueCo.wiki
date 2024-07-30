![asdf](https://i.imgur.com/tjfDOlK.png)

# Users

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| email         | string   | not null unique|
| first_name    | string   | not null       |
| last_name     | string   | not null       |
| username      | string   | not null unique|
| hashedPassword| string   | not null|

# Order Informations

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| id            | integer   | pk, not null  |
| order_number  | integer  | fk, not null|
| first_name    | string    | not null    |
| last_name     | string    | not null    |
| email         | string    | not null    |
| bill_address  | string    | not null    |
| bill_city     | string    | not null    |
| bill state    | string    | not null    |
| bill_zip_code | string    | not null    |
| ship_address  | string    | not null    |
| ship_city     | string    | not null    |
| ship state    | string    | not null    |
| ship_zip_code | string    | not null    |
| card_number   | string    | not null    |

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
| quantity      | integer   | not null      |

# Orders

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| user_id       | integer   |               |
| order_number  | integer   | pk, not null  |
| user_info     | integer   |               |
| registered    | bool      | not null      |
| status        | string    | not null      |

# Order_Items

| Column        | Data Type | Details       |
|---------------|-----------|---------------|
| order_number  | integer   | pk, not null  |
| item_id       | integer   | not null      |
| item_quantity | integer   | not null      |

# Wishlists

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

