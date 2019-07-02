# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - displays the user feed of most recent reviews
* `GET /api/user/:id` - user profile page
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - sign in
* `DELETE/api/session` - sign out

### `beers`
* `GET /api/beers` - returns created beers
* `GET /api/beers/:id` - returns a beer
* `POST /api/beers` - creates beer
* `PATCH /api/beers/:id` - edit a beer
* `DELETE /api/beers/:id` - delete a beer

### `reviews`
* `GET /api/reviews` - returns all reviews
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - delete a review

### `toasts`
* `POST /api/posts` - creates a toast
* `DELETE /api/posts/:id` - deletes a toast
