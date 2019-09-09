# Database Schema

## `customers`

|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
|`id`    | integer | not null, primary key |
| `email` | string     |    not null, indexed, unique |
| `password_digest` | string    |    not null |
| `session_token` | string      |    not null, indexed, unique |
| `first name` | string      |     |
| `last name` | string      |     |
| `birthday` | date      |  not null   |
| `zip code`| integer      |     |
| `phone number` | integer      |     |
| `height` | string      |     |
| `weight` | integer      |     |
| `bust size` | string      |     |
| `body type` | string      |     |
| `primary dress size` | integer      |     |
| `backup dress size` | integer      |     |
| `typical jean size` | integer      |     |
| `bust` | string      |     |
| `hips` | string      |     |
| `torso` | string      |     |
| `ribcage` | string      |     |
| `height` | string      |     |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |
  * index on `email, unique: true`
  * index on `session_token, unique: true`




## `products`
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `title` | string     |    not null|
| `designer_id` | integer      |  not null   |
| `description` | string     |    not null|
| `category` | category_id     |    not null|
| `season` | string      |  not null   |
| `occasion` | string      |  not null   |
| `price` | integer      |  not null   |
| `color`| string      | not null    |
| `formality` | string      |  not null   |
| `weather` | string      |   not null  |
| `body type` | string      |  not null   |
| `sleeves` | string      |  not null   |
| `length` | string      |    |
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |
* index on `title, unique: true`
* `designer_id` references `designers`

## `category`
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `category` | string     |    not null|
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |


## `items`
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `size` | integer     |    not null|
| `qty` | integer     |    not null|
| `product_id` | integer     |    not null|
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |
* `product_id` references `products`


## `shopping_cart`
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `customer_id` | integer     |    not null|
| `product_id` | number     |    not null|
| `start_date` | date     |    not null|
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |
* `customer_id` references `customers`
* `product_id` references `products`

## `reviews`
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `customer_id` | integer     |    not null|
| `product_id` | integer     |    not null|
| `body` | string     |    not null|
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |
* `customer_id` references `customers`
* `product_id` references `products`

## `likes`
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `customer_id` | integer     |    not null|
| `product_id` | integer     |    not null|
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |
* `customer_id` references `customers`
* `product_id` references `reviews`

## `designers`
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key |
| `designer_name` | string     |    not null|
| `created_at` | datetime     |    not null |
| `updated_at` | datetime     |    not null |
