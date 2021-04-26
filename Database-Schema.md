<a href="https://ibb.co/RjYQdSK"><img src="https://i.ibb.co/rdF5Nth/Screen-Shot-2021-04-24-at-3-11-41-PM.png" alt="Screen-Shot-2021-04-24-at-3-11-41-PM" border="0"></a>

### Users

| column name    | data type     |        details       |
| -------------- | ------------- | -------------------- | 
| id             | int           | not null, primary key|
| username       | string        | not null, unique     |
| email          | string	 | not null, unique     |
| hashed_password| string	 | not null             |

### Bookings

| column name    | data type     |        details       |
| -------------- | ------------- | -------------------- | 
| id             | int           | not null, primary key|
| start_date     | datetime      | not null             |
| end_date       | datetime	 | not null             |
| user_id        | int  	 | not null, foreign key|
| hostings_id    | int  	 | not null, foreign key|


### Reviews

| column name    | data type     |        details       |
| -------------- | ------------- | -------------------- | 
| id             | int           | not null, primary key|
| title          | string        | not null             |
| review         | string	 | not null             |
| recommended    | boolean  	 | not null             |
| hostings_id    | int  	 | not null, foreign key|
| user_id        | int  	 | not null, foreign key|

- user_id references user table
- hostings_id references hostings table


### Hostings

| column name     | data type     |        details       |
| --------------- | ------------- | -------------------- | 
| id              | int           | not null, primary key|
| name            | string        | not null             |
| description     | string	  | not null             |
| location_details| string  	  | not null             |
| states_id       | int  	  | not null, foreign key|
| owners_id       | int  	  | not null, foreign key|

- states_id references states table
- owners_id references user table


### States

| column name     | data type     |        details       |
| --------------- | ------------- | -------------------- | 
| id              | int           | not null, primary key|
| name            | string        | not null             |


### Accommodations_List

| column name       | data type     |        details       |
| ----------------- | ------------- | -------------------- | 
| id                | int           | not null, primary key|
| hostings_id       | int  	    | not null, foreign key|
| accommodations_id | int  	    | not null, foreign key|

- hostings_id references hostings table
- accommodations_id references accommodations table

### Accommodations 

| column name     | data type     |        details       |
| --------------- | ------------- | -------------------- | 
| id              | int           | not null, primary key|
| name            | string        | not null             |
| description     | string	  | not null             |

### Activities_List

| column name       | data type     |        details       |
| ----------------- | ------------- | -------------------- | 
| id                | int           | not null, primary key|
| hostings_id       | int  	    | not null, foreign key|
| activities_id     | int  	    | not null, foreign key|

- hostings_id references hosting table
- activities_id references activities table

### Activities 

| column name     | data type     |        details       |
| --------------- | ------------- | -------------------- | 
| id              | int           | not null, primary key|
| name            | string        | not null             |
| description     | string	  | not null             |
