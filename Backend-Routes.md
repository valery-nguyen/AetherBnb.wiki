# Backend Routes

## HTML
* `GET /` `StaticPagesController#root` (INDEX.JS?!?)
## API Endpoints

### `users`
* `GET /api/users/:user_id` - returns an individual user
* `POST /api/users/register` - registers a new user
* `POST /api/users/login` - logs in the user
* `PATCH /api/users/:user_id` - updates an individual user

### `spots`
* `GET /api/spots` - returns all spots 
* `GET /api/spots/:spot_id` - returns an individual spot

### `review`
* `GET /api/reviews` - gets all reviews
* `POST /api/reviews` - creates a new review

### `bookings`
* `GET /api/bookings` - gets all bookings
* `POST /api/bookings` - creates a new booking
* `DELETE /api/bookings/:booking_id` - deletes a booking

### `messages`
* `GET /api/messages` - gets all messages
* `POST /api/messages` - creates a new message


