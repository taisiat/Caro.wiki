## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

***

## API Endpoints

### Session
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### Users
* `GET /api/users/:id` - returns one user's full profile information. Also pulls in associated trip IDs, badge IDs, and favorited car IDs.
* `GET /api/users` - for all users returns subset of user data (name, account create date, verified to drive, and associated IDs for each user's badges and trips).
* `POST /api/users` - sign up

### Cars
* `GET /api/cars` - returns car index page information, with cars filtered by search criteria. Includes subset of car data (make, model, year, location, daily rate, and each car's associated IDs for trips, Host, reviews, images).
* `GET /api/cars/:id` - returns car's show page information containing its full detail, including associated IDs for features, trips, Host, reviews, images.

### Trips
* `GET /api/trips/:id` - returns trip's show page information containing its full detail. Also pulls in associated IDs for its extras and car's Host.
* `GET /api/trips` - all trips' subset of info (dates, driver ID, car ID).
* `POST /api/trips` - create a trip.
* `DELETE /api/trips/:id` - delete a trip.
* `PATCH /api/trips/:id` - edit a trip.

### Car Reviews
* `GET /api/reviews` - all car review data. Filtered by car.
* `POST /api/reviews` - create a review.
* `DELETE /api/reviews/:id` - delete a review.
* `PATCH /api/reviews/:id` - edit a review.

### Car Favorites
* `POST /api/favorites` - favorite a car
* `DELETE /api/favorites/:id` - unfavorite a car