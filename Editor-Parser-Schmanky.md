# Editor-Parser Schmanky
## UI Components

-   a single-line editor (an INPUT replacement)
    -   indicate if the ref is parsed or not
    -   hint at the item name
    -   be unobtrusive when not focused, but still indicate when attention is
        needed
-   a "list of editors" component w/ some sophistication for operating on a
    vertical list of editor components (a TEXTAREA replacement).
    -   pasting a multi-line string into one editor should split the string
        up and create N-1 new editors below the target for each of the
        second and subsequent lines pasted.
    -   up/down arrows should move to the prev/next editor (if there is one)
        AND maintain the caret position in the line.

## UI Changes

-   RecipeForm should use the "list of editors" above instead of TEXTAREA
    for accepting raw ingredients
-   AddRecipe and EditRecipe shouldn't allow the user to submit until all refs
    are parsed.
-   the "parse" button on ViewRecipe should cease to exist, and corrections
    will be made by editing the recipe, and using the editor(s) there. though
    there should still be clear visual indication that attention is needed.
-   "has unparsed ingredient(s)" should be a more flagrant visual cue in the
    UI, rather than only you open a recipe for viewing. E.g., decorate recipe
    title everywhere.

## DraftRecipeStore

-   no more `rawIngredients` string; rather the ingredients themselves will
    be edited directly. This means synthesizing a "parse result" for the
    current state of the ref (NOT how the parser would parse the raw).

## API Endpoints

-   `/api/recipe/_action` type `RECOGNIZE_ELEMENT` w/ parameterized with the
    raw string, and returning a parse result. Some additional parameterization
    of what type(s) of items should be name-matched will be needed too.

```
$ curl 'http://localhost:8080/api/recipe/_actions' \
   --data-binary '{"type":       "RECOGNIZE_ELEMENT",
                   "rawElement": "3 1/2 _Tbsp_ glerg"
                  }'
{
   "suggestions" : [
      {
         "target" : {
            "value" : 49,
            "type" : "ITEM",
            "end" : 18,
            "start" : 13
         },
         "name" : "peanut oil"
      }
   ],
   "ranges" : [
      {
         "value" : 3.5,
         "type" : "AMOUNT",
         "end" : 5,
         "start" : 0
      },
      {
         "value" : 6,
         "type" : "UNIT",
         "end" : 12,
         "start" : 6
      }
   ],
   "raw" : "3 1/2 _Tbsp_ glerg"
}
```

## Recognizer

To back the endpoint above accepting a raw string and caret position, and
returning a result containing two lists:

-   ranges (start/end codepoints, and "type")
-   completions (name, "type", and how to munge the string if accepted)

Raw strings are assumed (for now) to match this psuedo-grammar:

    ( amount units? )? prep? name prep? ("," prep)

The amount may be several words (e.g., "1 and 1/2"), but will always be at the
start of the line, and be identified by either a numeric digit, a vulgar
fraction, or one of a handful of "number words" (e.g., "one" or "half").

The units are only looked for if an amount is found, and may also be multiple
words (e.g., "fluid ounces"). They're never identifiable, other than by a "good
match" against the Unit repository.

The name identifies the repository Entity being referenced, and is the fuzziest
part of the whole shebang. Like units, names may be multiple words, and there
may be "prep" text around the name in a whole host of different configurations.
In addition, there may be multiple potential repositories to match into (e.g.,
when adding recipe ingredients, names can match `PantryItem` or `Recipe`).

The ability to textually "force" a substring to be units or name via some sort
of markup is desired. Markdown-style emphasis for units and quotes for the name
seem like reasonable starting points. E.g., `1 _rib_ chopped "celery"`.

## Repositories

Each repository needs to have a `fuzzyMatch(String guess)` (or something)
method which returns a `List` of matches, ordered by relevance. Each match
should have the candidate entity and some sort of "confidence rating" for the
match (from 0-1). These need to be _fast_, as they're going to get called a
lot.

-   Unit
-   PantryItem
-   Recipe