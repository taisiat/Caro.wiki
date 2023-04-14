# Postgres Database Schema

## `users`

|column name         | date type | details                   |   
|--------------------|-----------|---------------------------|
| `id`               | bigint    | not null, primary key     |   
| `username`         | string    | not null, indexed, unique |  
| `f_name`           | string    | not null                  |   
| `l_name`           | string    | not null                  |    
| `approved_to_drive`| boolean   | not null                  |    
| `email`            | string    | not null, indexed, unique |   
| `password_digest`  | string    | not null                  |   
| `session_token`    | string    | not null, indexed, unique |   
| `created_at`       | datetime  | not null                  |   
| `updated_at`       | datetime  | not null                  |   

index on `username`, unique: true
index on `email`, unique: true
index on `session_token`, unique: true
has_many `trips`
has_many `car_favorites`
has_many `car_ratings`
has_many `car_reviews`
has_many `cars`