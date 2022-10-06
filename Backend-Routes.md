## HTML
* `GET /` - `StaticPagesController#root`
## API Endpoints
### `users`
* `POST /api/users` - `sign up` 
* `GET /api/users` - `return the user information`
### `session`
* `POST /api/session` - `log in and displays homefeed`
* `DELETE /api/session` - `log out`
### `trails`
* `GET /api/trails` - `displays relevant trails`
### `parks`
* `GET /api/parks` - `display relevant parks` 
### `photos`
* `GET /api/trails/:trail_id/photos` - `display relevant photo about a specific trail`
### `reviews`
* `GET /api/trails/:trail_id/reviews` - `display relevant review about a specific trail`