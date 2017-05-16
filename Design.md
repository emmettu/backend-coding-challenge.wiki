# Design

The goal of this project for me was to make this service usable and robust, bellow I outline the features that increase usability and robustness.

## Response Message:
```
{  
   "suggestions":[  
      {  
         "name":"Airdrie",
         "latitude":51.30011,
         "longitude":-114.03528,
         "population":24673,
         "score":"0.8"
      }
   ],
   "message":"Query Success"
}
```

The message parameter displays whether or not the query was successful.

## Number of Results:

The user can specify the number of results by using the n querystring parameter to get the top n results by score.

eg.

```
https://whispering-temple-50475.herokuapp.com/suggestions/?q=Londo&n=5
```

Will return the top 5 cities that match "Londo", based on Python's SequenceMatcher.ratio() method.

## Population Search

```
https://whispering-temple-50475.herokuapp.com/suggestions/?population=40000
```

A user can search for cities based on how closely they match a given population.

## Close to Parameter

```
https://whispering-temple-50475.herokuapp.com/suggestions/?closeto=Edmonton
```

To prevent users from needing to look up latitude and longitude data, one may instead use the closeto parameter to search for cities near the city specified in the querystring.

## Optional Parameters

All parameters are optional, and only one is needed to start a search. So a user can search using any combination. eg. Just population, population and latitude, closeto and population etc.

## Scoring Method

To score a given city against a query, each query parameter is compared to the corresponding city value.

For names, Python's difflib [SequenceMatcher](https://docs.python.org/3/library/difflib.html#difflib.SequenceMatcher) SequenceMatcher class is used.

For integer values, the query parameter and city value are both normalized between 0 and 1 using the following formula
```
value = (value - min) / (max - min)
```
min and max values are computed on server startup based on the values in the database.

The difference of the values is the absolute value of the difference between query value and actual value.

The score is then calculated from the normalized values:

```
score = 1 / (diff + 1)
```

The score returned is the average score across all query parameters.