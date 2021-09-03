# Postgres Database Schema



### `users`

|   column name   	| data type 	|            details            	|
|:---------------:	|:---------:	|:-----------------------------:	|
|        `id`       	|  integer  	| not null, unique, primary key 	|
|      `email`      	|   string  	|   not null, unique, indexed   	|
|     `handle`  	|   string  	|   not null, indexed, unique   	|
|   `first_name`  	|   string  	|       not null, indexed   	        |
|   `last_name`  	|   string  	|       not null, indexed   	        |
|  `session_token`  	|   string  	|       not null, indexed         	|
| `password_digest` 	|   string  	|            not null           	|
|    `created_at`   	|  datetime 	|            not null           	|
|    `updated_at`   	|  datetime 	|            not null           	|

* index on `email, unique:true`
* index on `handle, unique:true`
* index on `session_token, unique:true`
* index on `first_name`
* index on `last_name`

***

### `profile`

|    column name   	| data type 	|            details            	|
|:----------------:	|:---------:	|:-----------------------------:	|
|        `id`        	|  integer  	| not null, unique, primary key 	|
|      `user_id`     	|  integer  	| not null, unique, foreign key 	|
|    `first_name`    	|   string  	|       not null, indexed       	|
|     `last_name`    	|   string  	|       not null, indexed       	|
|     `pronouns`     	|   string  	|                               	|
|     `location`     	|   string  	|            not null           	|
|     `headline`     	|    text   	|                               	|
| `current_position` 	|   string  	|                               	|
|     `industry`     	|   string  	|                               	|
|      `summary`     	|    text   	|                               	|
|    `created_at`    	|  datetime 	|            not null           	|
|    `updated_at`    	|  datetime 	|            not null           	|

* index on `first_name`
* index on `last_name`
* index on `user__id`
* index on `[:user_id, :id]`, unique: true
* `user_id` references `users`

***

### `education`

| column name 	| data type 	|            details            	|
|:-----------:	|:---------:	|:-----------------------------:	|
|      `id`     	|  integer  	| not null, unique, primary key 	|
|   `user_id`   	|  integer  	|     not null, foreign key, indexed    |
|  `profile_id` 	|  integer  	|     not null, foreign key, indexed    |
|    `school`   	|   string  	|            not null           	|
|    `degree`   	|   string  	|                               	|
|    `field`    	|   string  	|                               	|
|    `start`    	|   datetime  	|                               	|
|     `end`     	|   datetime  	|                               	|
|  `activities` 	|    text   	|                               	|
|     `gpa`     	|  float  	|                               	|
|  `created_at` 	|  datetime 	|            not null           	|
|  `updated_at` 	|  datetime 	|            not null           	|

* index on `user_id`
* index on `profile_id`
* `user_id` references `users`
* `profile_id` references `profile`
***

### `experience`

|  column name  	| data type 	|            details            	|
|:-------------:	|:---------:	|:-----------------------------:	|
|      `id`     	|  integer  	| not null, unique, primary key 	|
|   `user_id`   	|  integer  	|     not null, foreign key, indexed    |
|  `profile_id` 	|  integer  	|     not null, foreign key, indexed    |
|    `title`    	|   string  	|            not null           	|
|   `company`   	|   string  	|            not null           	|
|   `location`  	|   string  	|                               	|
|    `start`    	|   datetime  	|            not null                 	|
|     `end`     	|   datetime  	|            not null                  	|
|   `industry`  	|   string  	|                               	|
| `description` 	|    text   	|                               	|
|  `created_at` 	|  datetime 	|            not null           	|
|  `updated_at` 	|  datetime 	|            not null           	|

* index on `user_id`
* index on `profile_id`
* `user_id` references `users`
* `profile_id` references `profile`
***

### `connections`
|   column name  	| data type 	|             details            	|
|:--------------:	|:---------:	|:------------------------------:	|
|      `id`      	|  integer  	|  not null, unique, primary key 	|
| `connector_id` 	|  integer  	| not null, foreign key, indexed 	|
| `connected_id` 	|  integer  	| not null, foreign key, indexed 	|
|  `created_at`  	|  datetime 	|            not null            	|
|  `updated_at`  	|  datetime 	|            not null            	|

* index on `connector_id`
* index on `connected_id`
* index on `[:connector_id, :connected_id], unique: true`
* `connector_id` references `users`
* `connected_id` references `users`
***
### `posts`
|  column name 	| data type 	|            details            	|
|:------------:	|:---------:	|:-----------------------------:	|
|     `id`     	|  integer  	| not null, unique, primary key 	|
|  `author_id` 	|  integer  	|     not null, foreign key, indexed    |
|    `body`    	|    text   	|            not null           	|
| `created_at` 	|  datetime 	|            not null           	|
| `updated_at` 	|  datetime 	|            not null           	|

* index on `author_id`
* `author_id` references `users`

***

### `likes`
|  column name 	| data type 	|             details            	|
|:------------:	|:---------:	|:------------------------------:	|
|     `id`     	|  integer  	|  not null, unique, primary key 	|
|  `liker_id`  	|  integer  	| not null, foreign key, indexed 	|
| `likable_id` 	|  integer  	| not null, foreign key, indexed 	|
|    `type`    	|   string  	|        not null, indexed       	|
| `created_at` 	|  datetime 	|            not null            	|
| `updated_at` 	|  datetime 	|            not null            	|

* index on `liker_id`
* index on `likable_id`
* `liker_id` references `users`
* `likable_id` references `comments` or `posts`
* `type` references `comments` or `posts`

***
### `comments`
|  column name 	| data type 	|            details            	|
|:------------:	|:---------:	|:-----------------------------:	|
|     `id`     	|  integer  	| not null, unique, primary key 	|
|  `author_id` 	|  integer  	|     not null, foreign key, indexed    |
|   `parent_id` |  integer  	|     not null, foreign key, indexed    |
|    `body`    	|    text   	|            not null           	|
| `created_at` 	|  datetime 	|            not null           	|
| `updated_at` 	|  datetime 	|            not null           	|

* index on `author_id`
* index on `post_id`
* `author_id` references `users`
* `parent_id` references `posts`