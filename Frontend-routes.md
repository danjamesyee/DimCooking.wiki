# Frontend Routes

Our components are organized as follows:

* `Root`
    * `App`
        * `NavBar`
        * `Main Component`
        * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

* `/`
   * `Splash`
   * `RecommendedRecipeIndex`
      * `RecommendedRecipeIndexItem`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`
* `/recipe/:recipeId`
   * `RecipeDetail`
      * `SavedButton`
      * `CookedButton`
      * `Rating`
   * `TagIndex`
   * `CookingNoteIndex`
      * `CookingNoteIndexItem`
         * `LikeButton`
* `/recipe/:recipeId/cookingNotes/:cookingNoteId`
   * `CookingNoteDetail`
* `/recipe/:recipeId/cookingNotes/new`
   * `CookingNoteForm`
* `/savedRecipes`
  * `RecipeIndex`
     * `RecipeIndexItem`
* `/recommendedRecipes`
  * `RecipeIndex`
     * `RecipeIndexItem`