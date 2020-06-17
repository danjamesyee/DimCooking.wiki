# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### users
   * `POST /api/users` sign up
   * `GET /api/users/user_id/recipes` returns the user information of saved recipes

### session
   * `POST /api/session` - log in
   * `DELETE /api/session` - log out 