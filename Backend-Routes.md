## HTML
* `GET /` - `StaticPagesController#root`
## API Endpoints
### Users
* `POST /api/users` - `sign up` 
* `GET /api/users` - `return the user information`
* `PATCH /api/users` - `edit users information`
### Session
* `POST /api/session` - `log in and displays homefeed`
* `DELETE /api/session` - `log out`
### Trails
* `GET /api/trails` - `displays relevant trails`
### Parks
* `GET /api/parks` - `display relevant parks` 
### Photos
* `GET /api/trails/:trail_id/photos` - `display relevant photo about a specific trail`
### Reviews
* `GET /api/trails/:trail_id/reviews` - `display relevant review about a specific trail`