# Postgres Database Schema



### `users`

|   column name   	| data type 	|            details            	|
|:---------------:	|:---------:	|:-----------------------------:	|
|        `id`       	|  integer  	| not null, unique, primary key 	|
|      `email`      	|   string  	|   not null, unique, indexed   	|
|  `session_token`  	|   string  	|   not null, indexed, unique   	|
| `password_digest` 	|   string  	|            not null           	|
|    `created_at`   	|  datetime 	|            not null           	|
|    `updated_at`   	|  datetime 	|            not null           	|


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
|    `start`    	|   string  	|                               	|
|     `end`     	|   string  	|                               	|
|  `activities` 	|    text   	|                               	|
|     `gpa`     	|  integer  	|                               	|
|  `created_a`t 	|  datetime 	|            not null           	|
|  `updated_at` 	|  datetime 	|            not null           	|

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
|    `start`    	|   string  	|                               	|
|     `end`     	|   string  	|                               	|
|   `industry`  	|   string  	|                               	|
| `description` 	|    text   	|                               	|
|  `created_at` 	|  datetime 	|            not null           	|
|  `updated_at` 	|  datetime 	|            not null           	|

***

### `connections`
|   column name  	| data type 	|             details            	|
|:--------------:	|:---------:	|:------------------------------:	|
|      `id`      	|  integer  	|  not null, unique, primary key 	|
| `connector_id` 	|  integer  	| not null, foreign key, indexed 	|
| `connected_id` 	|  integer  	| not null, foreign key, indexed 	|
|  `created_at`  	|  datetime 	|            not null            	|
|  `updated_at`  	|  datetime 	|            not null            	|

***
### `posts`
|  column name 	| data type 	|            details            	|
|:------------:	|:---------:	|:-----------------------------:	|
|     `id`     	|  integer  	| not null, unique, primary key 	|
|  `author_id` 	|  integer  	|     not null, foreign key, indexed    |
|    `body`    	|    text   	|            not null           	|
| `created_at` 	|  datetime 	|            not null           	|
| `updated_at` 	|  datetime 	|            not null           	|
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

***
### `comments`
|  column name 	| data type 	|            details            	|
|:------------:	|:---------:	|:-----------------------------:	|
|     `id`     	|  integer  	| not null, unique, primary key 	|
|  `author_id` 	|  integer  	|     not null, foreign key, indexed    |
|   `post_id`  	|  integer  	|     not null, foreign key, indexed    |
|    `body`    	|    text   	|            not null           	|
| `created_at` 	|  datetime 	|            not null           	|
| `updated_at` 	|  datetime 	|            not null           	|
