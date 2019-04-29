# Backend Routes
## HTML
* `GET /` `StaticPagesController#root` (INDEX.JS?!?)
## API Endpoints
### `users`
* `GET /api/users` - returns all users
* `GET /api/users/:user_id` - returns an individual user, plus its associated profile, bookings, messages and reviews
* `POST /api/users/register` - registers a new user and creates a new profile for them
* `POST /api/users/login` - logs in the user
* `PATCH /api/users/:user_id/ - updates a user and their profile
### `spots`
* `GET /api/spots` - returns all spots and their associated bookings and reviews
* `GET /api/spots/:spot_id` - returns an individual spot, plus its associated reviews, bookings and host
### `review`
* `POST /api/reviews` - creates a new review
### `bookings`
* `POST /api/bookings` - creates a new booking
### `messages`
* `POST /api/messages` - creates a new message

