# Postgres Database Schema

## `users`

|column name         | date type | details                   |   
|--------------------|-----------|---------------------------|
| `id`               | bigint    | not null, primary key     |   
| `username`         | string    | not null, indexed, unique |  
| `first_name`       | string    | not null                  |   
| `last_name`        | string    | not null                  |    
| `approved_to_drive`| boolean   | not null                  |  
| `badges`           | text      | array:true, default: []   |      
| `email`            | string    | not null, indexed, unique |   
| `password_digest`  | string    | not null                  |   
| `session_token`    | string    | not null, indexed, unique |   
| `created_at`       | datetime  | not null                  |   
| `updated_at`       | datetime  | not null                  |   

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* has_many `trips`
* has_many `car_favorites`
* has_many `car_reviews`
* has_many `cars`
* badges array includes IDs of user badges whose value is mapped in `user_badges` table

***

## `cars`

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |   
| `make`             | string    | not null                       |   
| `model`            | string    | not null                       |     
| `year`             | integer   | not null                       |
| `trim`             | string    | not null                       |
| `mpg`              | integer   | not null                       |
| `body_style`       | string    | not null                       |
| `seats`            | integer   | not null                       |
| `category`         | string    | not null                       |
| `features`         | text      | array:true, default: []        |      
| `description`      | text      | not null                       |
| `daily_rate`       | integer   | not null                       |  
| `location`         | text      | array:true                     |  
| `host_id`          | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   

* `host_id` references `users`
* index on `host_id`
* belongs_to `host`
* has_many `trips`
* has_many `car_reviews`
* `features` array includes IDs of car features whose value is mapped in `car_features` table

***

## `trips` (joins table)

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |   
| `start_date`       | datetime  | not null                       |
| `end_date`         | datetime  | not null                       |
| `start_hour`       | integer   | not null                       |
| `end_hour`         | integer   | not null                       |
| `add_ons`          | text      | array:true, default: []        |
| `insurance`        | string    | not null                       |
| `price`            | integer   | not null                       |      
| `driver_id`        | bigint    | not null, indexed, foreign key |   
| `car_id`           | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   

* `driver_id` references `users`
* index on `driver_id`
* belongs_to `driver`
* `car_id` references `cars`
* index on `car_id`
* belongs_to `car`
* `add_ons` array includes IDs of trip add-ons whose value is mapped in `trip_add_ons` table

***

## `car_reviews` (joins table)

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |   
| `star_rating`      | integer   | not null                       |
| `review`           | text      | not null                       |
| `driver_id`        | bigint    | not null, indexed, foreign key |   
| `car_id`           | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   

* `driver_id` references `users`
* index on `driver_id`
* belongs_to `driver`
* `car_id` references `cars`
* index on `car_id`
* belongs_to `car`

***

## `car_favorites` (joins table)

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |   
| `driver_id`        | bigint    | not null, indexed, foreign key |   
| `car_id`           | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   

* `driver_id` references `users`
* index on `driver_id`
* belongs_to `driver`
* `car_id` references `cars`
* index on `car_id`
* belongs_to `car`


***

## `user_badges`

|column name         | date type | details               |   
|--------------------|-----------|-----------------------|
| `id`               | bigint    | not null, primary key |   
| `description`      | string    | not null              |   
| `created_at`       | datetime  | not null              |   
| `updated_at`       | datetime  | not null              |   

***

## `car_features`

|column name         | date type | details               |   
|--------------------|-----------|-----------------------|
| `id`               | bigint    | not null, primary key |   
| `description`      | string    | not null              |   
| `created_at`       | datetime  | not null              |   
| `updated_at`       | datetime  | not null              |   

***

## `trip_add_ons`

|column name         | date type | details               |   
|--------------------|-----------|-----------------------|
| `id`               | bigint    | not null, primary key |   
| `description`      | string    | not null              |   
| `created_at`       | datetime  | not null              |   
| `updated_at`       | datetime  | not null              |   