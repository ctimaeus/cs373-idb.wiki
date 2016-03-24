Conceptual model of Cocktail and Ingredient objects.

***NOTE:*** this is *not* exactly how the data is stored in the database. We will be using PostgreSQL, so there will be relationships instead of "lists" of elements, and many-to-many relationships will have a junction table along with some extra attributes (for example, a cocktail will have many ingredients, an ingredient can be used in many cocktails, and we store the amount of the ingredient used in the junction table).

# Cocktail
Represents a cocktail - a completed alcoholic drink. 
Attributes:
* name: the name of the cocktail.
* ingredients: a list of ingredients that the cocktail requires. Also includes the amount and unit for each ingredient.
* recipe: a description of how to create the cocktail.
* glass: the glass that the cocktail is meant to be served in. Not a hard requirement, simply a suggestion.
* image: an image of the completed cocktail.

# Ingredient
Attributes:
* name: the name of the ingredient.
* cocktails: a list of the cocktails that use the ingredient.
* alcoholic: a true/false value for whether the ingredient is alcoholic or not.
* numberOfCocktails
* image: an image of the ingredient.

---
# UML Models
Graphical representations of data model. Shows relationships and the cardinality of those relationships.

## Conceptual
This is the conceptual model for the database. It is not what is implemented in PostgreSQL, but instead is how we conceptualize the model. Note that it does not include the junction table.

[[images/ConceptualUML.png]]

# Relational
This is the relational model for the database. This is how the data will *actually* be stored in PostgreSQL. The intermediary table is to allow for a many to many relationship between Cocktails and Ingredients. It also has columns for amount and unit - what would have been an attribute on a relationship conceptually.

[[images/RelationalUML.png]]