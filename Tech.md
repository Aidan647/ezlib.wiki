* # Add
  * ###  Unlock recipe
    * #### ezlib.tech.add.unlock_recipe(tech_name, recipe)
      * Add recipe as unlock-recipe effect to tech

  * ###  Unlock modifer
    * #### ezlib.tech.add.unlock_recipe(tech_name, effect, modifier, _ammo_category_)
      * Add effect to tech
      * **ammo_category** needed only if **effect** is ammo-damage or gun-speed

  * ###  Prerequisites
    * #### ezlib.tech.add.prerequisites(tech_name, tech_name_2)
      * Add **tech_name_2** as prerequisites to **tech_name**

* # Remove
  * ###  Unlock recipe
    * #### ezlib.tech.remove.unlock_recipe(tech_name, recipe)
      * Removes unlock-recipe effect from tech _(if have)_

  * ###  Unlock modifer
    * #### ezlib.tech.remove.unlock_recipe(tech_name, effect, _ammo_category_)
      * Removes effect from tech _(if have)_
      * **ammo_category** is optional only if **effect** is ammo-damage or gun-speed

  * ###  Prerequisites
    * #### ezlib.tech.remove.prerequisites(tech_name, tech_name_2)
      * Removes **tech_name_2** as prerequisites to **tech_name**

* # Find
  * ###  Unlock recipe
    * #### ezlib.tech.find.unlock_recipe(recipe)
      * Returns tech name(s) as table or string which contains recipe

  * ###  Unlock modifer
    * #### ezlib.tech.find.unlock_modifer(type, _modifier_)
      * Returns tech name(s) as table or string which contains effect type
      * **modifier** is optional filter and can be any number

* # Get
  * ### List
    * **ezlib.tech.get.list(_value_)**
    * [More is here](https://github.com/Aidan647/ezlib/wiki/get.list)
    * Returns all technology list or string
    * **Value** can be table only in tech format uses as filter