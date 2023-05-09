# Routes and functionalities

A user is defined by their API key token in the `x-bp2022-ap1-api-key` header.

See more here: https://bp2022-ap1.github.io/bp2022-ap1/

# API Definition (OpenAPI 3.0)

We use the OpenAPI 3.0 to describe our REST APIs. You can find the API Definition in `postman/`.
Some helpful resources are the [OpenAPI 3.0 Tutorial by Smartbear](https://support.smartbear.com/swaggerhub/docs/tutorials/openapi-3-tutorial.html) and the [OpenAPI 3.0 Documentation by Swagger](https://swagger.io/docs/specification/about/).

### `/postman/schemas`

You can find the definition of component schemas in `/postman/schemas`. These contain the definition of the configuration classes in OpenAPI 3.0. 

### `/postman/paths`

You can find in `/postman/paths` the definition of the endpoints and the allowed HTTP request, including the expected responses.

# Postman

Postman provides a API testing, definition and documenting tools. We use a shared workspace to collaborate (please ask Antony for access if needed).
You can define APIs with OpenAPI3, build HTTP requests and generate flask code and documentation. 
Use the built HTTP requests to test the API locally.
Checkout the postman [learning center](https://learning.postman.com/docs/introduction/overview/) to get use to it.