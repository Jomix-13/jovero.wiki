# Users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| username  | varchar | not null, indexed, unique |
| email  | varchar  | not null, indexed, unique  |
| hashed_password  | binary string | not null |
| created_at  | datetime | not null  |
| updated_at  | datetime | not null  |

* index on `username, unique: true`
* index on `email, unique: true`


# business
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id|	integer|	not null, primary key|
|ownerId|	integer	|not null, foreign key|
|title|	varchar	|not null|
|description|	text	|not null|
|address|	varchar	|not null|
|city|	varchar	|not null|
|state|	varchar	|not null|
|zipcode|	varchar	|not null|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `ownerId` references `users` table

# reviews
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer|	not null, primary key|
|userId	|integer	|not null, foreign key|
|businessId|	integer|	not null, foreign key|
|rating|	integer	|not null, foreign key|
|answer|	text	|not null, foreign key|
|created_at|	datetime|	not null|
|updated-at|	datetime|	not null|

* `userId` references `users` table
* `businessId` references `business` table