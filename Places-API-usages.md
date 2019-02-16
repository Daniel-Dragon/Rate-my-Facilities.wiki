# PLACES API

## Place Search

### Nearby Search Requests

`https://maps.googleapis.com/maps/api/place/nearbysearch/output?parameters`

**output:** _json / xml_

**required parameters:**
* key: API Key
* location: Coordinates location from which to search from `latitude,longitude`
* radius OR rankby=distance: If radius, the radius in meters in which to search. If rankby=distance, do not include radius, and one or more parameter of type, keyword, or name is required.

**optional parameters:**
* keyword: Term to search by including but not limited to name, type, address, reviews
* language: Language code representing in which spoken language to return the results
* minprice: 0-4, minimum boundary of least expensive to most expensive
* maxprice: 0-4, maximum boundary of least expensive to most expensive
* name: Use keyword instead
* opennow: Return only locations that are open now
* rankby: _prominence (default):_ Sorts results based on importance.  _distance:_ Biases search results in ascending order by distance from specified location.
* type: Restricts results to places matching specified type. (See Footnote 1 for list of supported types)
* pagetoken: Returns the next 20 results from a previously run search.



**Footnote 1:** LIST OF SUPPORTED TYPES https://developers.google.com/places/web-service/supported_types