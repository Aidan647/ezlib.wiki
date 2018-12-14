* # Add 
  * ### Ingredient  
    * #### ezlib.recipe.add.ingredient(recipe_name, ingredient, amount, _type_)
    * Adds ingredient to recipe _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"  

  * ### Result  
    * #### ezlib.recipe.add.result(recipe_name, ingredient, amount, _type_)
    * Adds ingredient to recipe _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"
      * **Danger** can damage localization 

* #  Remove
  * ###  Ingredient
    * #### ezlib.recipe.remove.ingredient(recipe_name, ingredient)
    * Removes ingredient from recipe _(if have difficulty removes from both)_

  * ###  Result
    * #### ezlib.recipe.remove.result(recipe_name, ingredient)
    * Removes ingredient from recipe _(if have difficulty removes from both)_
      * **Danger** works only if recipe have result**s** or you add new result

* #  Replace
  * ### Ingredient
    * #### ezlib.recipe.replace.ingredient(recipe_name, ingredient_old, ingredient_new, amount, _type_)
    * Replacing ingredient ingredient_old to ingredient_new _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"

  * ### Result
    * #### ezlib.recipe.replace.result(recipe_name, ingredient_old, ingredient_new, amount, _type_)
    * Replacing ingredient ingredient_old to ingredient_new _(if have difficulty adds to both)_
      * **Type** is optional "item" can be changed to "fluid" by 1 or "fluid"
      * **Danger** can damage localization


* # Find
  * ###  Ingredient
    * #### ezlib.recipe.find.ingredient(ingredient)
    * Returns recipe name(s) as table or string which contains ingredient

  * ###  Result
    * #### ezlib.recipe.find.result(ingredient)
    * Returns recipe name(s) as table or string which contains ingredient

* # Get
  * ### List
    * **ezlib.recipe.get.list(_value_)**
    * [More is here](https://github.com/Aidan647/ezlib/wiki/get.list)
    * Returns all recipe list or string
    * **Value** can be table only in recipe format uses as filter

  * ### Ingredient 
    * **ezlib.recipe.get.ingredient(recipe_name)** or 
    * **ezlib.recipe.get.ingredient({recipe_name = "name", _type = "type", difficulty = "difficulty", ingredient = "ingredient"_})**
    * Returns ingredient list or **true/false**
      * **Type** is optional filter can be 1, 2, "item" or "fluid"
      * **Difficulty** is optional can be 0, 1, "normal" or "expensive" _(default is normal)_
      * **Ingredient** is optional can be any item/fluid name _(if used returns_ **true/false**_)_

  * ### Result 
    * **ezlib.recipe.get.result(recipe_name)** or 
    * **ezlib.recipe.get.result({recipe_name = "name", _type = "type", difficulty = "difficulty", ingredient = "ingredient"_})**
    * Returns result list or **true/false**
      * **Type** is optional filter can be 1, 2, "item" or "fluid"
      * **Difficulty** is optional can be 0, 1, "normal" or "expensive" _(default is normal)_
      * **Ingredient** is optional can be any item/fluid name _(if used returns_ **true/false**_)_



