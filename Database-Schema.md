### Users:

| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| email         	| string    	| not null, unique, indexed 	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, unique, indexed 	|
| first_name    	| string    	| not null                  	|
| last_name     	| string    	| not null                  	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|

### Distilleries:
| column name 	| data type 	| details                   	|
|-------------	|-----------	|---------------------------	|
| id          	| integer   	| not null, primary key     	|
| name        	| string    	| not null, unique, indexed 	|
| region_id    	| integer    	| not null, indexed         	|
| description 	| text      	| not null                  	|

### Bottles:
| column name   	| data type 	| details                   	|
|---------------	|-----------	|---------------------------	|
| id            	| integer   	| not null, primary key     	|
| name          	| string    	| not null, unique, indexed 	|
| description   	| text      	| not null                  	|
| distillery_id 	| integer   	| not null, indexed         	|
| age           	| integer   	|                           	|
| price           	| float   	| not null                    	|
| release_year  	| integer   	|                           	|
* photos of each bottle linked via ActiveRecord and AWS

### Regions:
| column name 	| data type 	| details                   	|
|-------------	|-----------	|---------------------------	|
| id          	| integer   	| not null, primary key     	|
| name        	| string    	| not null, unique, indexed 	|

### Ratings:
A joins table to track users' saved bottles, ratings and reviews

| column name 	| data type 	| details                      	|
|-------------	|-----------	|------------------------------	|
| user_id     	| integer   	| not null, indexed            	|
| bottle_id   	| integer   	| not null, indexed            	|
| rating      	| integer   	| not null, indexed, range 1-5 	|
| review      	| text      	| not null                     	|