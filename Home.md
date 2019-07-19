## Glossary

- `Ingredient`: an item used in a recipe
- `PantryItem`: an `Ingredient` which is is acquired ready-to-go. E.g., a jar of spaghetti sauce, used for making pizza.
- `AggregateIngredient`: a `Ingredient` composed of a collection of `IngredientRefs`. E.g., homemade spaghetti sauce, used for making pizza.
- `IngredientRef`: a quantity:`Ingredient`:preparation tuple
- `Recipe`: an `AggregateIngredient` with directions for making a specific dish
- `MealPlan`: a collection of `Recipe` in temporal groups describing a planned series of cooking events
- `Menu`: a `Recipe` comprised of several other sub-`Recipe`s. E.g., _Chili_ and _Cornbread_, with _Garden Salad_ and _Honey Mustard Dressing_.
- `ShoppingList`: an aggregate list of all `PantryItems` needed for an arbitrary set of `AggregateIngredient`s

## Use Them!

- Sally wants to browse through her `Recipe` library to assemble a `MealPlan` for the week, and then create a `ShoppingList` to make a single trip to the store for everything.
- Johann has a great _Fried Chicken_ `Recipe`, and wants to group it with his _Waffles_ `Recipe` into a _Chicken and Waffles_ `Meal` so it's easier to add to a `MealPlan`.