### Age Validation

On our Splash page, the links to the Cocktails table index and the Ingredients table index are hidden until you enter a birthday that puts you above 21 in the selection lists and hit 'Validate Age'. To achieve this, we implemented a function and new environment variables into the Splash page that takes in age variables input by the user and compares them with the current day's date. Once the year difference is confirmed to be greater than or equal to 21 years, the Cocktails and Ingredients buttons appear for the user to click on.

## Search

#### Back-End

Since prebuilt solutions kept erroring out, we decided to implement search from scratch. To do so, an inverted index was created for both cocktails and ingredients in the form `{'<word1>': {<id1>, <id2>, ...}, '<word2>': {...}, ...}`.

When the front-end sends a query, the query is split by word, and a list containing all relevant sets is populated. The list is filtered by using the `reduce` function. To generate the "and" results, the following lambda is used: `reduce(lambda x, y: x & y, cocktail_sets)`. To generate the "or" results, the following lambda is used: `reduce(lambda x, y: x | y, cocktail_sets)`. Finally, these results are dumped to JSON and returned. The format of the resulting JSON is as follows: `{'cocktails': {'and': {<and results>}, 'or': {<or results>}}, 'ingredients': {'and': {<and results>}, 'or': {<or results>}}}`

#### Front-End

For the front end, a search input box was added to the menu bar. This enables users of the website to search for cocktails, ingredients or even random word(s) from wherever they are in the website. Once a user enters a query in the search box and clicks submit, the Search Controller routes the user to the search page. In the Search Controller, a HTTP request is made to the /api/search with the query given in the header. This is where it gets a little complicated...

The HTTP request made to the search API returns a JSON object with a list of ingredients and a list of cocktails. Each of the ingredients and cocktails objects contains two lists. These lists correlate with the AND search for the query and the OR search. Both of these lists contain numbers, which are the ID's of the ingredients or the cocktails that contain the query term(s) somewhere in them. So then, each of those lists are iterated through and an HTTP request is made to gather all the data about the ingredient or cocktail. 

Our search contains four global arrays: drinks_or, drinks_and, items_and, and items_or. Each of these lists contain the data gathered from the response of the HTTP request. The drinks holds the cocktails information and the items hold the ingredients information. 

To display the results, we decided to to show four tables, if all the criteria is met. Two tables for ingredients, split between the OR and AND results. Two tables for cocktails, split between the OR and AND results. Each table displays at most 3 items at a time in order to reduce the clutter of the page. Each table has a pagination below it, in which the user can use to view more cocktails or ingredients. Pagination was set up using angularUtils-pagination. Each table is required to have its own pagination-id so that it only controls the results for it's table. The query term is bold when it is found in a table cell. Each row in the table is clickable, and takes the user to the appropriate page that displays the ingredient or cocktail.

There are some special cases were not all the tables are displayed. If the query is just one word, only two tables are shown: one for cocktails and one for ingredients. If the query entered is not found on the website, then no results are shown, and a message is shown telling the user that their search had no results. If one of the four arrays is empty then that certain table is not shown to the user. 

