> # Database Schema
## Tables

* [Users](https://github.com/Niyatihd/FullStackProject/wiki/Schema#users)
* [Projects](https://github.com/Niyatihd/FullStackProject/wiki/Schema#projects)
* [Comments](https://github.com/Niyatihd/FullStackProject/wiki/Schema#comments)
* [Follows](https://github.com/Niyatihd/FullStackProject/wiki/Schema#follows-joins-table)

## `users`

| column name      | data type          | details  	                |
|----------	   |---------------	|-------	                |
| id 	           | left-aligned  	| not null, primary key 	|
| username 	   | integer      	| not null, indexed   	        |
| email 	   | string 	        | not null, indexed, unique    	|
| password_digest  | string 	        | not null              	|
| session_token    | string 	        | not null, indexed, unique     |
| created_at 	   | datetime 	        | not null               	|
| updated_at 	   | datetime 	        | not null              	|

Associations: * has_many: :follows, 
              * has_many: :projects, through: :follows, source: :project
              * has_many: :project_comments

## `projects`

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| id 	           | integer    	| not null, primary key |
| user_id 	   | integer      	| not null, foreign_key, indexed   	|
| name             | string 	        | not null, indexed    	|
| type             | string 	        | not null       	|
| created_at 	   | datetime 	        | not null      	|
| updated_at 	   | datetime 	        | not null      	|

Associations: * belongs_to: :author, 
              * has_many: :follows
              * has_many: :users, through: :follows, source: :user
              * has_many: :comments

## `comments`

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| id 	           | integer    	| not null, primary key |
| body 	           | text       	| not null       	|
| author_id 	   | integer 	        | not null, foreign_key, indexed    	|
| project_id 	   | integer 	        | not null, foreign_key, indexed    	|

Associations: * belongs_to: :author, 
              * belongs_to: :project

## `follows` (joins table)

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| id 	           | integer    	| not null, primary key |
| project_id	   | integer       	| not null, foreign_key, indexed       	|
| user_id 	   | integer 	        | foreign_key, indexed 	|

Associations: * belongs_to: :user, 
              * belongs_to: :project

> # Photos and Videos in Active storage


***


## `photos`

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| id 	           | integer    	| not null, primary key |
| photo_link 	   | string       	| not null       	|
| user_id 	   | integer 	        | not null, foreign_key, indexed    	|
| project_id 	   | integer 	        | not null, foreign_key, indexed    	|

## `videos`

|column name   	   | data type          | details 	        |
|----------	   |---------------	|-------	        |
| id 	           | integer    	| not null, primary key |
| video_link 	   | string       	| not null       	|
| user_id 	   | integer 	        | not null, foreign_key, indexed    	|
| project_id 	   | integer 	        | not null, foreign_key, indexed    	|

***
