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

### recipes
   * `GET /api/recipes` recipe index
   * `GET /api/recipes/recipe_id` returns recipe

### tags
   * `GET /api/tags/tag_id` return recipes by tag

### cooking notes
   * `GET /api/recipes/recipe_id/cooking_notes` - returns cooking notes on a recipe
   * `GET /api/recipes/recipe_id/cooking_notes/cooking_note_id` - returns a cooking note
   * `POST /api/recipes/recipe_id/cooking_notes` - create cooking note
   * `DELETE /api/recipes/recipe_id/cooking_notes/cooking_note_id` - delete cooking note

### saved
   * `POST /api/saved_recipes/` - add a recipe to saved list
   * `DELETE /api/saved_recipes/recipe_id` - delete a recipe from saved list 