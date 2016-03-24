Documentation for the API exposed to the internet at large.

**NOTE: All endpoints respond only to GET requests**

# Cocktails
### `/api/cocktail/`
Returns a json object containing an array of objects that contain cocktail names and ids

Sample request:

`GET http://mixopedia.me/api/cocktail`

Sample result:
```
{
    'cocktails': [
        {
            'name': 'Old Fashioned',
            'id': 1
        },
        {
            'name': 'Margarita',
            'id': 2
        },
        .
        .
        .
    ]
}
```

TODO: get id by name?
TODO: less verbose for descriptions for now
TODO: ordering
### `/api/cocktail/<id>/`
* Returns a json object containing all data on the specified cocktail

Sample request:

`GET http://mixopedia.me/api/cocktail/1`

Sample result:
```
{
    'id': 1,
    'name': 'Old Fashioned',
    'ingredients': [
        {
            'name': 'whiskey',
            'quantity': 2,
            'unit': 'ounces'
        },
        {
            'name': 'sugar',
            'quantity': 1,
            'unit': 'tsp'
        },
        {
            'name': 'bitters',
            'quantity': 3,
            'unit': 'dashes'
        }
    ],
    'recipe': 'Place bitters and sugar in glass, add whiskey, stir.',
    'glass': 'old fashioned glass',
    'imageURL': '/static/images/cocktails/old+fashioned.jpg'
}
```

### `/api/cocktail/<id>/name`
* Get the name of a cocktail by id

Sample request:

`GET http://mixopedia.me/api/cocktail/1/name`

Sample result:
```
{
    'name': 'Old fashioned'
}
```

### `/api/cocktail/<id>/ingredients/`
* Returns a json object containing an array of ingredients necessary to make the cocktail

Sample request:

`GET http://mixopedia.me/api/cocktail/1/ingredients`

Sample result:
```
{
    'ingredients': [
        {
            'name': 'whiskey',
            'quantity': 2,
            'unit': 'ounces'
        },
        {
            'name': 'sugar',
            'quantity': 1,
            'unit': 'tsp'
        },
        {
            'name': 'bitters',
            'quantity': 3,
            'unit': 'dashes'
        }
    ]
}
```

### `/api/cocktail/<id>/glass/`
* Get the type of glass that the specified cocktail is meant to be served in

Sample request:

`GET http://mixopedia.me/api/cocktail/1/glass`

Sample result:
```
{
    'glass': 'old fashioned glass'
}
```

### `/api/cocktail/<id>/recipe/`
* Get the recipe for the specified cocktail

Sample request:

`GET http://mixopedia.me/api/cocktail/1/recipe`

Sample result:
```
{
    'recipe': 'Place bitters and sugar in glass, add whiskey, stir.' 
}
```

### `/api/cocktail/<id>/image/`
* Get the image of the specified cocktail

Sample request:

`GET http://mixopedia.me/api/cocktail/1/image`

Sample result:
```
{
    'imageURL': '/static/images/cocktails/old+fashioned.jpg'
}
```

---

# Ingredients
### `/api/ingredient/`
* Returns a json object containing an array of objects that contain ingredient names and ids

Sample request:

`GET http://mixopedia.me/api/ingredient`

Sample result:
```
{
    'ingredients': [
        {
            'name': 'whiskey',
            'id': 1
        }
        {
            'name': 'sugar',
            'id': 2
        }
        {
            'name': 'bitters',
            'id': 3
        },
        .
        .
        .
    ]
}
```

### `/api/ingredient/<id>`
* Returns a json object containing all data on the specified ingredient

Sample request:

`GET http://mixopedia.me/api/ingredient/1`

Sample result:
```
{
    'id': 1,
    'name': 'whiskey',
    'cocktails': [
        1,
        15,
        27
    ],
    'alcoholic': true,
    'numberOfCocktails': 3,
    'image': '/static/images/ingredients/whiskey.jpg'
}
```

### `/api/ingredient/<id>/name/`
* Get the name of an ingredient by id

Sample request:

`GET mixopedia.me/api/ingredient/1/name`

Sample result:
```
{
    'name': 'whiskey'
}
```

### `/api/ingredient/<id>/cocktails/`
* Get a list of cocktails that use the ingredient

Sample request:

`GET http://mixopedia.me/api/ingredient/1/cocktails`

Sample result:
```
{
    'cocktails': [
        {
            'name': 'Old Fashioned',
            'id': 1,
        },
        {
            'name': 'Whiskey Sour',
            'id': 15,
        }
        {
            'name': 'The Retox',
            'id': 27,
        }
    ]
}
```

### `/api/ingredient/<id>/image/`
* Get the image of the specified ingredient

Sample request:

`GET http://mixopedia.me/api/ingredient/1/image`

Sample result:
```
{
    'imageURL': '/static/images/ingredients/whiskey.jpg'
}
```

### `/api/ingredient/<id>/numcocktails/`
* Get the number of cocktails the ingredient is used in

Sample request:

`GET http://mixopedia.me/api/ingredient/1/numcocktails`

Sample result:
```
{
    'numCocktails': 3
}
```

---

# Example code
Getting and using a request from `/api/cocktails`
```
#!/usr/bin/env python3

import json
import requests
import sys


def main():
    # Send the request
    res = requests.get('http://www.mixopedia.me/api/cocktails')

    # Check for errors
    try:
        res.raise_for_status()
    except Exception as exc:
        print('Error downloading page: {0}'.format(exc))
        sys.exit(0)
    
    # Load result into json
    j = json.loads(res.text)

    # Do what you please with the data
    print(j)

    '''
    {
        'cocktails': [
            {
                'name': 'Old Fashioned',
                'id': 1
            },
            {
                'name': 'Margarita',
                'id': 2
            },
            .
            .
            .
        ]
    }
    '''


if __name__ == '__main__':
    main()
```