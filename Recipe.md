* # Ingredient
  * ###  Remove
    * #### ezlib.recipe.ingridient.remove({recipe_name="recipe_name", ingredient="ingredient"})
    * Removes ingredient from recipe (_if have difficulty removes from both_)

  * ### Add  
    * #### ezlib.recipe.ingredient.add(recipe_name, ingredient, amount, type)
    * Adds ingredient to recipe (_if have difficulty adds to both_)
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"

  * ### Replace
    * #### ezlib.recipe.ingredient.replace(recipe_name, ingredient_old, ingredient_new, amount, type)
    * Replacing ingredient ingredient_old to ingredient_new(_if have difficulty adds to both_)
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"
