# Postgres Database Schema

## `users`

|column name          | date type | details                   |   
|---------------------|-----------|---------------------------|
| `id`                | bigint    | not null, primary key     |   
| `first_name`        | string    | not null                  |   
| `last_name`         | string    | not null                  |    
| `approved_to_drive` | boolean   | not null, default:true    |  
| `is_superhost`      | boolean   | not null, default:false   |  
| `is_clean_certified`| boolean   | not null, default:false   |  
| `email`             | string    | not null, indexed, unique |   
| `phone_number`      | string    | not null                  |
| `profile_pic_url`   | string    | not null                  |
| `password_digest`   | string    | not null                  |   
| `session_token`     | string    | not null, indexed, unique |   
| `created_at`        | datetime  | not null                  |   
| `updated_at`        | datetime  | not null                  |   

* index on `email`, unique: true
* index on `session_token`, unique: true
* has_many `trips`
* has_many `car_favorites`
* has_many `car_reviews`
* has_many `cars`
* has_many `badges`

***

## `cars`

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          | 
| `make`             | string    | not null                       |   
| `model`            | string    | not null                       |     
| `year`             | integer   | not null                       |
| `mpg`              | integer   | not null                       |
| `doors_count`      | integer   | not null                       |
| `seats_count`      | integer   | not null                       |
| `category`         | string    | not null                       |
| `automatic`        | boolean   | not null, default:true         |
| `description`      | text      | not null                       |
| `guidelines`       | text      | not null                       |
| `daily_rate`       | integer   | not null                       |  
| `location`         | text      | array:true                     |  
| `active`           | boolean   | not null, default:true         |  
| `host_id`          | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   

* `host_id` references `users`
* index on `host_id`
* belongs_to `host`
* has_many `trips`
* has_many `car_reviews`
* has_many `features`
* has_many `car_images`

***

## `trips`

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |  
| `status`           | string    | not null                       | 
| `start_date`       | datetime  | not null                       |
| `end_date`         | datetime  | not null                       |
| `start_hour`       | integer   | not null                       |
| `end_hour`         | integer   | not null                       |
| `delivery_info`    | text      | not null                       |
| `protection_plan`  | string    | not null                       |
| `payment_method`   | string    | not null                       |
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
* has_many `extras`

***

## `car_reviews`

|column name             | date type | details                        |   
|------------------------|-----------|--------------------------------|
| `id`                   | bigint    | not null, primary key          |   
| `star_rating`          | integer   | not null                       |
| `cleanliness_rating`   | integer   | not null                       |
| `maintenance_rating`   | integer   | not null                       |
| `communication_rating` | integer   | not null                       |
| `convenience_rating`   | integer   | not null                       |
| `accuracy_rating`      | integer   | not null                       |
| `review`               | text      | not null                       |
| `driver_id`            | bigint    | not null, indexed, foreign key |   
| `car_id`               | bigint    | not null, indexed, foreign key |   
| `created_at`           | datetime  | not null                       |   
| `updated_at`           | datetime  | not null                       |   

* `driver_id` references `users`
* index on `driver_id`
* belongs_to `driver`
* `car_id` references `cars`
* index on `car_id`
* belongs_to `car`
* `car_id` unique within scope of `driver_id`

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
* `car_id` unique within scope of `driver_id`

***

## `badges` - depr due to fields living on users table

|column name         | date type | details               |   
|--------------------|-----------|-----------------------|
| `id`               | bigint    | not null, primary key |  
| `title`            | string    | not null              |   
| `description`      | text      | not null              |   
| `created_at`       | datetime  | not null              |   
| `updated_at`       | datetime  | not null              |   

* has_one `icon`

***

## `user_badges` (joins table)  - depr due to fields living on users table

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |  
| `user_id`          | bigint    | not null, indexed, foreign key |   
| `badge_id`         | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   
 
* `user_id` references `users`
* index on `user_id`
* belongs_to `user`
* `badge_id` references `badges`
* index on `badge_id`
* belongs_to `badge`
* `badge_id` unique within scope of `user_id`

***

## `features`

|column name         | date type | details               |   
|--------------------|-----------|-----------------------|
| `id`               | bigint    | not null, primary key |   
| `title`            | string    | not null              |   
| `created_at`       | datetime  | not null              |   
| `updated_at`       | datetime  | not null              |   

* has_one `icon`

***

## `car_features` (joins table)

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |  
| `car_id`           | bigint    | not null, indexed, foreign key |   
| `feature_id`       | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   
 
* `car_id` references `cars`
* index on `car_id`
* belongs_to `car`
* `feature_id` references `features`
* index on `feature_id`
* belongs_to `feature`
* `feature_id` unique within scope of `car_id`

***

## `extras` - depr, out of scope

|column name         | date type | details               |   
|--------------------|-----------|-----------------------|
| `id`               | bigint    | not null, primary key |   
| `title`            | string    | not null              |   
| `description`      | text      |                       | 
| `price`            | integer   | not null              |     
| `created_at`       | datetime  | not null              |   
| `updated_at`       | datetime  | not null              |   

* has_one `icon`

***

## `trip_extras` (joins table)  - depr, out of scope

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |  
| `trip_id`          | bigint    | not null, indexed, foreign key |   
| `extra_id`         | bigint    | not null, indexed, foreign key |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   
 
* `trip_id` references `trips`
* index on `trip_id`
* belongs_to `trip`
* `extra_id` references `extras`
* index on `extra_id`
* belongs_to `extra`
* `extra_id` unique within scope of `trip_id`

***

## `car_images`

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |  
| `car_id`           | bigint    | not null, indexed, foreign key |   
| `image_url`        | string    | not null                       |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   
 
* `car_id` references `cars`
* index on `car_id`
* belongs_to `car`

***

## `icons`

|column name         | date type | details                        |   
|--------------------|-----------|--------------------------------|
| `id`               | bigint    | not null, primary key          |  
| `icon_id`          | bigint    | not null, indexed, foreign key |   
| `image_url`        | string    | not null                       |   
| `created_at`       | datetime  | not null                       |   
| `updated_at`       | datetime  | not null                       |   
 
* `icon_id` references `extras` and `features` and `badges` (polymorphic)
* index on `icon_id`
* belongs_to `extra` and `feature` and `badge`