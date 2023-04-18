## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

***

## API Endpoints

### Session
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Users
* `GET /api/users` - returns user's information containing their own profile detail, their trips (dates and trip's car mini module - see below), their favorite cars (each with car mini-module)
* `POST /api/users` - sign up

### Cars
* `GET /api/cars` - returns car index page information, with cars filtered by search criteria. Includes each car's car mini-module
* `GET /api/cars/:id` - returns car's show page information containing its full detail, its car images, Host name / profile pic / badges, trips count, features, features icons, Host's badge icons, reviews

### Trips
* `GET /api/trips/:id` - returns trip's show page information containing its full detail, trip extras, trip's car's car mini module, car additional detail (plate, car guidelines), Host name / profile pic / trips count / create date / contact info, driver name / profile pic
* `POST /api/trips` - create a trip. In addition to trip info, includes car mini module
* `DELETE /api/trips/:id` - delete a trip. In addition to trip info, includes car mini module
* `PATCH /api/trips/:id` - edit a trip. In addition to trip info, includes car mini module

### Car Reviews
* `POST /api/reviews` - create a review. Lives on car show page (which includes full car information).
* `DELETE /api/reviews/:id` - delete a review. Lives on car show page (which includes full car information).
* `PATCH /api/reviews/:id` - edit a review. Lives on car show page (which includes full car information).

### Car Likes
* `POST /api/likes` - like a car
* `DELETE /api/likes/:id` - unlike a car

*Car mini-module includes this car information: make / model / year / location / daily rate, car images, car's trip count, car's host's badges, car's star rating