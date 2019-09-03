# Database Schema

## users

|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
|id    | integer | not null, primary key |
| email | string     |    not null, indexed, unique |
| password_digest | string    |    not null |
| session_token | string      |    not null, indexed, unique |
| first name | string      |     |
| last name | string      |     |
| birthday | date      |  not null   |
| zip code| integer      |     |
| phone number | integer      |     |
| height | string      |     |
| weight | integer      |     |
| bust size | string      |     |
| body type | string      |     |
| primary dress size | integer      |     |
| backup dress size | integer      |     |
| typical jean size | integer      |     |
| bust | string      |     |
| hips | string      |     |
| torso | string      |     |
| ribcage | string      |     |
| height | string      |     |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |


## products
|column name	| data type     | details  |
| ------------- |:-------------:| -----:|
|id    | integer | not null, primary key |
| category | string     |    not null|
| season | string      |  not null   |
| occasion | string      |  not null   |
| price | integer      |  not null   |
| colors| string      | not null    |
| formality | string      |  not null   |
| weather | string      |   not null  |
| body type | string      |  not null   |
| designer | string      |  not null   |
| sleeves | string      |  not null   |
| length | string      |    |
| created_at | datetime     |    not null |
| updated_at | datetime     |    not null |