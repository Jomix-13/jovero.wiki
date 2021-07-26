# Users
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| userName  | varchar | not null, indexed, unique |
| email  | varchar  | not null, indexed, unique  |
| hashedPassword  | binary string | not null |
| createdAt  | datetime | not null  |
| updatedAt  | datetime | not null  |

* index on `username, unique: true`
* index on `email, unique: true`


# business
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id|	integer|	not null, primary key|
|ownerId|	integer	|not null, foreign key|
|title|	varchar	|not null|
|description|	text	|not null|
|image|	varchar	|not null|
|address|	varchar	|not null|
|city|	varchar	|not null|
|state|	varchar	|not null|
|zipCode|	varchar	|not null|
|createdAt|	datetime|	not null|
|updatedAt|	datetime|	not null|

* `ownerId` references `users` table

# reviews
| Column Name   | Data Type     | Details       |
| ------------- | ------------- | ------------- |
|id	|integer|	not null, primary key|
|userId	|integer	|not null, foreign key|
|businessId|	integer|	not null, foreign key|
|rating|	integer	|not null, foreign key|
|answer|	text	|not null, foreign key|
|createdAt|	datetime|	not null|
|updatedAt|	datetime|	not null|

* `userId` references `users` table
* `businessId` references `business` table