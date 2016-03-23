Documentation for the API exposed to the internet at large.

**NOTE: All endpoints respond only to GET requests**

# Cocktails
### /api/cocktail/
* Returns a json object containing an array of objects that contain cocktail names and ids

TODO: get id by name?
TODO: less verbose for descriptions for now
TODO: ordering
### /api/cocktail/*\<id>*/
* Returns a json object containing all data on the specified cocktail

### /api/cocktail/*\<id>*/name
* Get the name of a cocktail by id

### /api/cocktail/*\<id>*/ingredients/
* Returns a json object containing an array of ingredients necessary to make the cocktail

### /api/cocktail/*\<id>*/glass/
* Get the type of glass that the specified cocktail is meant to be served in

### /api/cocktail/*\<id>*/recipe/
* Get the recipe for the specified cocktail

### /api/cocktail/*\<id>*/image/
* Get the image of the specified cocktail

---

# Ingredients
### /api/ingredient/
* Returns a json object containing an array of objects that contain ingredient names and ids

### /api/ingredient/*\<id>*
* Returns a json object containing all data on the specified ingredient

### /api/ingredient/*\<id>*/name/
* Get the name of an ingredient by id

### /api/ingredient/*\<id>*/cocktails/
* Get a list of cocktails that use the ingredient

### /api/ingredient/*\<id>*/image/
* Get the image of the specified ingredient

### /api/ingredient/*\<id>*/numcocktails/
* Get the number of cocktails the ingredient is used in
TODO: should this still be json for consistency, or just the number itself?
