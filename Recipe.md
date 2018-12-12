* # Ingredient
  * ###  Remove
    * #### ezlib.recipe.ingridient.remove(recipe_name, ingredient)
    * Removes ingredient from recipe _(if have difficulty removes from both)_

  * ### Add  
    * #### ezlib.recipe.ingredient.add(recipe_name, ingredient, amount, _type_)
    * Adds ingredient to recipe _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"

  * ### Replace
    * #### ezlib.recipe.ingredient.replace(recipe_name, ingredient_old, ingredient_new, amount, _type_)
    * Replacing ingredient ingredient_old to ingredient_new _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"

  * ### Get 
    * **ezlib.recipe.ingredient.get(recipe_name)** or 
    * **ezlib.recipe.ingredient.get({recipe_name = "name", _type = "type", difficulty = "difficulty", ingredient = "ingredient"_})**
    * Returns ingredient list or **true/false**
      * **Type** is optional filter can be 1, 2, "item" or "fluid"
      * **Difficulty** is optional can be 0, 1, "normal" or "expensive" _(default is normal)_
      * **Ingredient** is optional can be any item/fluid name _(if used returns_ **true/false**_)_

* # Result
  * ###  Remove
    * #### ezlib.recipe.result.remove(recipe_name, ingredient)
    * Removes ingredient from recipe _(if have difficulty removes from both)_
      * **Danger** works only if recipe have result**s** or you add new result

  * ### Add  
    * #### ezlib.recipe.result.add(recipe_name, ingredient, amount, _type_)
    * Adds ingredient to recipe _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"
      * **Danger** can damage localization 

  * ### Replace
    * #### ezlib.recipe.result.replace(recipe_name, ingredient_old, ingredient_new, amount, _type_)
    * Replacing ingredient ingredient_old to ingredient_new _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"
      * **Danger** can damage localization

  * ### Get 
    * **ezlib.recipe.result.get(recipe_name)** or 
    * **ezlib.recipe.result.get({recipe_name = "name", _type = "type", difficulty = "difficulty", ingredient = "ingredient"_})**
    * Returns result list or **true/false**
      * **Type** is optional filter can be 1, 2, "item" or "fluid"
      * **Difficulty** is optional can be 0, 1, "normal" or "expensive" _(default is normal)_
      * **Ingredient** is optional can be any item/fluid name _(if used returns_ **true/false**_)_

* # Find
  * ###  Ingredient
    * #### ezlib.recipe.find.ingredient(ingredient)
    * Returns recipe name(s) as table or string which contains ingredient

* # Get
  * ### List
    * **ezlib.recipe.get.list(_value_)**
    * [More is here](https://github.com/Aidan647/ezlib/wiki/get.list)
    * Returns all recipe list or string
    * **Value** can be table only in recipe format uses as filter

