## Database Schema Design

![SkyHighOps-database-schema]

[SkyHighOps-database-schema]: https://res.cloudinary.com/djuzk5um3/image/upload/v1716838468/SkyHighOps/Untitled_5_jhg4nq.png


## `User`

| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| firstname   | string(55)    | not null                |
| lastname    | string(55)    | not null                |
| username    | string(55)    | not null                |
| email       | string(55)    | not null                |
| employee_id | integer(55)   |                         |
| created_at  | datetime  | not null                |
| updated_at  | datetime  | not null                |

## `Owner`

| column name   | data type | details                                                 |
|---------------|-----------|---------------------------------------------------------|
| id            | integer   | not null, primary key                                   |
| aircraft_id   | integer   | not null, foreign key references aircraft(id)           |
| firstName     | string(55)    | not null                                                |
| lastName      | string(55)    | not null                                                |
| address       | string(55)    | not null                                                |
| email         | string (55)   | not null, unique                                        |
| phoneNumber   | string(10)   |                                                         |
| paymentType   | string(10)    |                                                         |
| notes(55)         | string    |                                                         |
| created_at    | datetime  | not null, default current timestamp                     |
| updated_at    | datetime  | not null, default current timestamp                     |

## `Aircraft`

| column name           | data type | details                                           |
|-----------------------|-----------|---------------------------------------------------|
| id                    | integer   | not null, primary key                             |
| user_id               | integer   | not null, foreign key    |
| parking_spot_id       | integer   | not null, foreign key  |
| plane_image           | string(55)    | not null                                          |
| tailNumber            | string(55)    | not null                                          |
| manufacturer          | string(55)    | not null                                          |
| model                 | string(55)    | not null                                          |
| max_takeoff_weight    | string(10)   | not null                                          |
| seating_capacity      | string(10)    | not null                                          |
| last_time_fueled      | datetime  | not null                                          |
| operational_status    | string(10)    | not null                                          |
| fuelType              | string(10)    | not null                                          |
| active_owners         | string    |                                                   |
| notes(10)                 | string    |                                                   |
| created_at            | datetime  | not null, default current timestamp               |
| updated_at            | datetime  | not null, default current timestamp               |

## `Fuel_Order`

| column name   | data type | details                                                 |
|---------------|-----------|---------------------------------------------------------|
| id            | integer   | not null, primary key                                   |
| aircraft_id   | integer   | not null, foreign key references aircraft(id)           |
| fuelType      | string(10)    | not null                                                |
| request_by    | string(10)    | not null                                                |
| positivePrist | string(10)    |                                                         |
| quantity      | string(10)    | not null                                                |
| paid(10)          | string    |                                                         |
| serviced      | string    |                                                         |
| order_date    | datetime  | not null                                                |
| created_at    | datetime  | not null, default current timestamp                     |
| updated_at    | datetime  | not null, default current timestamp                     |

## `Parking_Spot`

| column name  | data type | details                                                 |
|--------------|-----------|---------------------------------------------------------|
| id           | integer   | not null, primary key                                   |
| user_id      | integer   | not null, foreign key references user(id)               |
| aircraft_id  | integer   | not null, foreign key references aircraft(id)           |
| spot_number  | string(10)    | not null                                                |
| spot_size    | string(10)    | not null                                                |
| is_occupied  | boolean   | not null                                                |
| created_at   | datetime  | not null, default current timestamp                     |
| updated_at   | datetime  | not null, default current timestamp  

