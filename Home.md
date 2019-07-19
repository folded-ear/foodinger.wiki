## Glossary

- `Ingredient`: an item used in a recipe.
- `PantryItem`: an `Ingredient` which is is acquired ready-to-go. E.g., "spaghetti sauce", used for making _Pizza_.
- `AggregateIngredient`: a `Ingredient` composed of a collection of `IngredientRefs`. E.g., a _Spaghetti Sauce_ `Recipe`, used for making _Pizza_.
- `IngredientRef`: a `Quantity`:`Ingredient`:preparation tuple.
- `Recipe`: an `AggregateIngredient` with directions for making a specific dish.
- `MealPlan`: a collection of `Recipe` in temporal groups describing a planned series of cooking events.
- `Menu`: a `Recipe` comprised of several other sub-`Recipe`s. E.g., _Chili_ and _Cornbread_, with _Garden Salad_ and _Honey Mustard Dressing_.
- `ShoppingList`: an aggregate list of all `PantryItems` needed for an arbitrary set of `AggregateIngredient`s.
- `Quantity`: a numeric value, plus an optional `UnitOfMeasure`, specifying an amount of something. If no `UnitOfMeasure` is set, the numeric value is simply a count. E.g., "4 grams paprika" or "3 eggs".
- `UnitOfMeasure`: a unit that may be used to specify a `Quantity` of something.

## Use Them!

- Sally wants to browse through her `Recipe` library to assemble a `MealPlan` for the week, and then create a `ShoppingList` to make a single trip to the store for everything.
- Johann has a great _Fried Chicken_ `Recipe`, and wants to group it with his _Waffles_ `Recipe` into a _Chicken and Waffles_ `Meal` so it's easier to add to a `MealPlan`, but still be able to add them separately as well.

## Style Guide

- types should be `ClassNamed` (e.g., `UserPreference`)
- `PantryItem` literals should be "lowercase and quoted" (e.g., "kosher salt")
- `AggregateIngredient` (and subtypes) literals should be _Capitalized and Italicized_ (e.g., _Beef Stew_, _Thanksgiving Dinner_, _Plan for July 19-25_)