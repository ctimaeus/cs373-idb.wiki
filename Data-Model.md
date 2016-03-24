# Conceptual Model

***NOTE:*** the conceptual model is *not* exactly how the data is stored in the database - it is simply how it is modeled conceptually.

## Cocktail
Represents a cocktail - a completed alcoholic drink. 

Attributes:
* name: the name of the cocktail.
* ingredients: a list of ingredients that the cocktail requires. Also includes the amount and unit for each ingredient.
* recipe: a description of how to create the cocktail.
* glass: the glass that the cocktail is meant to be served in. Not a hard requirement, simply a suggestion.
* image: an image of the completed cocktail.

## Ingredient
Represents an ingredient - individual parts of the cocktails.

Attributes:
* name: the name of the ingredient.
* cocktails: a list of the cocktails that use the ingredient.
* alcoholic: a true/false value for whether the ingredient is alcoholic or not.
* numberOfCocktails
* image: an image of the ingredient.

---

# Relational Model

The relational model is almost exactly the same as the conceptual model, except instead of having "lists" of cocktails and ingredients, there will be a junction table joining the Cocktail and Ingredient tables together. This is necessary because there exists a many-to-many relationship between Cocktails and Ingredients: each Cocktail can have many Ingredients, and each Ingredient can be associated with many Cocktails. Because it is not possible to model this with only two tables in a relational database, a third table, CocktailIngredient was created. Each row contains a foreign key to a Cocktail, a foreign key to an Ingredient, and columns for amount and unit, to store how much of each Ingredient is needed in each Cocktail.

---

# UML Models
Graphical representations of data model. Shows relationships and the cardinality of those relationships.

## Conceptual
This is the conceptual model for the database. It is not what is implemented in PostgreSQL, but instead is how we conceptualize the model. Note that it does not include the junction table.

[[images/ConceptualUML.png]]

# Relational
This is the relational model for the database. This is how the data will *actually* be stored in PostgreSQL. The intermediary table is to allow for a many to many relationship between Cocktails and Ingredients. It also has columns for amount and unit - what would have been an attribute on a relationship conceptually.

[[images/RelationalUML.png]]