> # Database Schema
## `Tables`

* [Users](https://github.com/Niyatihd/FullStackProject/wiki/Schema#users)
* [Projects](https://github.com/Niyatihd/FullStackProject/wiki/Schema#projects)
* [Comments](https://github.com/Niyatihd/FullStackProject/wiki/Schema#comments)
* [Follows](https://github.com/Niyatihd/FullStackProject/wiki/Schema#follows-joins-table)

## `users`

| column name      | data type          | details  	                |
|----------	   |---------------	|-------	                |
| `id` 	           | integer      	| not null, primary key 	|
| `username` 	   | integer      	| not null, indexed, unique   	        |
| `email` 	   | string 	        | not null, indexed, unique    	|
| `password_digest`| string 	        | not null              	|
| `session_token`  | string 	        | not null, indexed, unique     |
| `created_at` 	   | datetime 	        | not null               	|
| `updated_at` 	   | datetime 	        | not null              	|

Associations: 
* `has_many: :authored_projects`
* `has_many: :follows` 
* `has_many: :followed_projects,` 

   `through: :follows, source: :project`
* `has_many: :project_comments`

## `projects`

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| `id` 	           | integer    	| not null, primary key |
| `author_id` 	   | integer      	| not null, foreign_key, indexed   	|
| `title`          | string 	        | not null, indexed, unique    	|
| `description`    | text 	        | not null, indexed    	|
| `created_at` 	   | datetime 	        | not null      	|
| `updated_at` 	   | datetime 	        | not null      	|

* `author_id` references `users`
* index on `:title, unique: true`

Associations: 
* `belongs_to: :author` 
* `has_many: :follows`
* `has_many: :followers,`
     
     `through: :follows, source: :user`
* `has_many: :steps,`
* `has_many: :comments`

## `steps`

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| `id` 	           | integer    	| not null, primary key |
| `title` 	   | string     	| not null, indexed     |
| `description`	   | text       	| not null, indexed              |
| `project_id` 	   | integer 	        | not null, foreign_key, indexed 	|

* `project_id` references `projects`
* index on `:project_id`
* index on `:title`
* index on `:description`

Associations: 
* `belongs_to: project` 

## `comments`

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| `id` 	           | integer    	| not null, primary key |
| `body` 	   | text       	| not null, indexed      	|
| `author_id` 	   | integer 	        | not null, foreign_key, indexed    	|
| `project_id` 	   | integer 	        | not null, foreign_key, indexed    	|

* `project_id` references `projects`
* `author_id` references `users`

Associations: 
* `belongs_to: :author` 
* `belongs_to: :project`

## `follows` (joins table)

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| `id` 	           | integer    	| not null, primary key |
| `project_id`	   | integer       	| not null, foreign_key, indexed       	|
| `user_id` 	   | integer 	        | not null, foreign_key, indexed 	|

* `project_id` references `projects`
* `user_id` references `users`
* index on `[:project_id, :user_id], unique: true`

Associations: 
* `belongs_to: :user`, 
* `belongs_to: :project`

## Photos and Videos in Active storage



