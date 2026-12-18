# API testing with Postman

| Collection | Requests | Focus |
| --- | ---: | --- |
| [JSONPlaceholder CRUD](jsonplaceholder-crud.postman_collection.json) | 4 | Create, read, update and delete; status-code assertions |
| [Postman Echo](postman-echo.postman_collection.json) | 2 | GET, POST and response assertions |
| [API testing practice](api-testing-practice.postman_collection.json) | 13 | Fake Store API, JSONPlaceholder, invalid routes and missing resources |

## Running the collections

Import a JSON file into Postman, select a request and send it to the corresponding practice API. Review the response and any assertions under Test Results.

## Notes on the original exercises

- The CRUD collection contains status-code assertions.
- The missing-post request in the larger collection has an original assertion for HTTP 200 and a body containing `title`.

The collections contain original request payloads and test scripts. HTTPS is made explicit for the Echo requests. No requests were re-run while preparing this portfolio.
