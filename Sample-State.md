```javascript 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "djyee",
        email: "danjamesyee@gmail.com",
        firstName: "Daniel",
        lastName: "Yee",
        savedRecipeIds: [2],
        cookedRecipeIds: [1,2],
        recommendedRecipeIds: [2],

      },
      2: {
        id: 2,
        username: "tbone123",
        email: "tchambers@gmail.com",
        firstName: "Travis",
        lastName: "Chambers",
        savedRecipeIds: [1],
        cookedRecipeIds: [3],
        recommendedRecipeIds: [1],
      }
		},
    recipes: {
      1: {
        id: 1,
        title: "Shrimp Dumpling(蝦餃)",
        summary: "",
	ingredients: "",
        preparation: "",
        rating: 4,
        ratingsIds: [1],
        cookingNotesIds: [2],
        recipeTagsIds: [2],
         
      },
      2: {
        id: 2,
        title: "Barbecue Pork Bun (叉燒包)",
        summary: "",
        ingredients: "",
        preparation: "",
        rating: 4,
        ratingsIds: [2],
        cookingNotesIds: [1],
        recipeTagsIds: [1],
      }
    },
    ratings: {
      1: {
        id: 1,
        recipeId: 1,
        rating: 4
      },
      2: {
        id: 2,
        recipeId: 2,
        rating: 4
      }
    },
    cookingNotes: {
      1: {
        id: 1,
        recipeId: 2,
        authorId: 1,
        body: "",
        cookingNoteLikesIds: [1]
      },
      2: {
        id: 2,
        recipeId: 1,
        authorId: 2,
        body: "",
        cookingNoteLikesIds: [2, 3]
      }
    },
    savedRecipes: {
      1: {
        id: 1,
        recipeId: 1,
        userId: 2
      },
      2: {
        id: 2,
        recipeId: 2,
        userId: 1
      },
    },
    cookedRecipes: {
      1: {
        id: 1,
        recipeId: 1,
        userId: 1
      },
      2: {
        id: 2,
        recipeId: 2,
        userId: 1
      },
      3: {
        id: 3,
        recipeId: 4,
        userId: 2
      }
    },
    recommendedRecipes: {
      1: {
        id: 1,
        recipeId: 1,
        userId: 2
      },
      2: {
        id: 2,
        recipeId: 2,
        userId: 1
      },
    },
    cookingNoteLikes: {
      1: {
        id: 1,
        recipeId: 1,
        cookingNoteId: 1
      },
      2: {
        id: 2,
        recipeId: 1,
        cookingNoteId: 2
      },
      3: {
        id: 3,
        recipeId: 1,
        cookingNoteId: 2
      }
    },
    recipeTags: {
      1: {
        id: 1,
        recipeId: 1,
        tagId: 1
      },
      2: {
        id: 2,
        recipeId: 1,
        tagId: 2
      },
      3: {
        id: 3,
        recipeId: 2,
        tagId: 3
      }
    },
    tags: {
      1: {
        id: 1,
        content: ""
      },
      2: {
        id: 2,
        content: ""
      },
      3: {
        id: 3,
        content: ""
      }
    }
  },
  ui: {
  },
  errors: {
  },
  session: { currentUserId: 1 }
}
```