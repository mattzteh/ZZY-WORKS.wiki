# Postgresql Database Schema

### `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| integer   	| not null, primary key     	|
| `first_name`      	| string    	| not null                  	|
| `last_name`       	| string    	| not null                  	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `email`           	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many comments`
* `has_many likes`
* `has_many waitlists`
* `has_many groupbuys`
***
### `products`
| column name 	| data type 	| details                   	|
|-------------	|-----------	|---------------------------	|
| `id`          	| integer   	| not null, indexed, unique 	|
| `name`        	| string    	| not null, indexed, unique 	|
| `price`       	| integer   	| not null, indexed         	|
| `color`       	| string    	| n/a                       	|
| `plate`    	| string    	| n/a                       	|
| `specs`       	| text      	| not null                  	|
| `optional_accesories`      	| string  	| not null                  	|
| `include`      	| string  	| not null                  	|
| `firmware`      	| string  	| n/a                  	|
| `created_at`  	| datetime  	| not null                  	|
| `updated_at`  	| datetime  	| not null                  	|
***
### `cart_items`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, foreign key |
| product_id  | integer   | not null, foreign key |
| quantity    | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
***
### `likes`
| column name 	| data type 	| details                        	|
|-------------	|-----------	|--------------------------------	|
| `id`          	| integer   	| not null, indexed, unique      	|
| `user_id`     	| integer   	| not null, indexed, foreign key 	|
| `comment_id`  	| integer   	| not null, indexed, foreign key 	|
| `product_id`  	| integer   	| not null, indexed, foreign key 	|
| `created_at`  	| datetime  	| not null                       	|
| `updated_at`  	| datetime  	| not null                       	|
***
### `comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `commenter_id` | integer   | not null, foreign key |
| `body`         | text      | not null              |
| `product_id`   | integer  | not null, foreign_key  |
| `created_at`   | datetime  | not null              |
| `updated_at`   | datetime  | not null              |
***



