# Planner

In general, sort of like the task list, but:

-   hierarchical
-   items are an element editor (not an input)
-   the chrome supports more types of interactions (not just complete/delete)

A user should be able to create N "planners", each with their own URL and ACL.

## Views

### Planning View

A big-ass list of everything, with some sort of way to browse the recipe library
to find new stuff to either drag onto the plan, or maybe click a button to
stage it. This is the main data entry view, supporting all interactions.

### Shopping View

A list of each distinct grocery item, with it's quantity aggregated across the
plan, presented as a flattened store-ordered list, with UI to mark an item
acquired. Assume for now that if you get any of an item, you'll get all of it.
If that doesn't happen (store only has a few apples?), the user will have to
manually create a new item for the remainder.

### Execution View

A list of non-completed items, mostly collapsed, with drill-through. And
highlight the non-acquired ones, probably recursively. This will be the view for
the "house dashboard", as well as the place you click on "Enchiladas" to get the
recipe to cook from (though at that point it won't be recipe anymore, it'll be
the planned recipe derivative).

## UI Interaction

-   create new item
    -   hit ENTER w/in an item (only at end?)
    -   paste multi-line text to create an item per line
    -   select a recipe from the library (create items for its elements)
    -   template out "days of week" sections (custom user templates?)
-   delete item
    -   button
    -   DELETE/BACKSPACE w/ empty text
-   move item up/down
    -   keyboard shortcut
    -   drag handle
-   nest item in/out
    -   keyboard shortcut
    -   drag handle
-   select a range of items
    -   keyboard shortcut
    -   click+modifier
-   expand/collapse an item's children
-   mark an item acquired (should be recursive)
-   mark an item complete (should be recursive)

## Data Lifecycle

Items on a planner are values, not references, though items created via adding
a recipe from the library should retain a reference to the "recipe add" event
that created them. Unclear exactly what that means, but referencing the recipe
directly doesn't allow for making the same thing twice w/in the same plan.

## Questions

-   what happens to _instructions_ when a recipe is added to a plan?
-   how do you add non-item notes to a plan?
