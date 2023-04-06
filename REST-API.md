# Routes and functionalities

A user is defined by their API key token in the `x-bp2022-ap1-api-key` header.

## Token

### `GET /token`

Get all token if current user is admin.

### `POST /token`

Create new token with specified permission specified in body if current user is admin.

### `GET /token/:id`

Get information about token if current user is admin.

### `DELETE /token/:id`

Remove token if current user is admin.

## Simulation configuration

Routes to create, edit or delete a top simulation configuration instance if current user is admin.

### `GET /simulation`

Get all simulation configurations connected to a user.

### `POST /simulation`

Create a new simulation. Returns id connected to the simulation to connect components or runs to it.

### `GET /simulation/:id`

Get all information about a simulation, including the ids of connected components and runs.

### `DELETE /simulation/:id`

Delete a simulation configuration and every connected component and run.

#### `PUT /simulation/:id`

Edit the name or description of a simulation configuration.

### Component configuration

The following routes should be available for every component. We'll use the `fault-injection` for now.

### `GET /component/fault-injection?simulation=simulation_id`

Get all configurations of the fault injection connected to a user and a simulation if wanted.

### `POST /component/fault-injection`

Create a new instance of the fault injection component. It needs the id of the connected simulation in the body. It returns the id related to the component.

### `GET /component/fault-injection/:id`

Get all information about a simulation, including connected component and run configurations.

### `DELETE /component/fault-injection/:id`

Delete a configuration of a fault injection component instance, including the connection to the simulation.

### `PUT /component/fault-injection/:id`

Edit the configuration values of an instance of the fault injection component.

### Special for data science component: `GET /component/data-science/:id/result?run=run_id`

Return the results of the data science component given an id of a completed run. We'll change the name of the component and add query parameters.

### Special for spawner configuration: `/schedule`

Create, delete and update schedules. You can use them in the Spawner Configuration.

## Simulation run configuration

### `GET /run?simulation=simulation_id`

Get all simulation runs connected to a user and connected to a simulation configuration if wanted.

### `POST /run`

Create and starts a new run given a simulation configuration. Returns id connected to the run to collect results later.

### `GET /run/:id`

Return information about the run, e.g., the progress.

### `DELETE /run/:id`

Delete a run and the connected results. If the run is still running, it'll cancel it.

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