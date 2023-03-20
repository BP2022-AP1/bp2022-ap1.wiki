# REST API

A user is defined by their API key token in the `x-bp2022-ap1-api-key` header.

## Routes and functionalities

### Simulation configuration

Routes to create, edit or delete a top simulation configuration instance.

#### `GET /simulation`

Get all simulation configurations connected to a user.

#### `PUT /simulation`

Create a new simulation. Returns id connected to the simulation to connect components or runs to it.

#### `GET /simulation/:id`

Get all information about a simulation, including the ids of connected components and runs.

#### `DELETE /simulation/:id`

Delete a simulation configuration and every connected component and run.

#### `PATCH /simulation/:id`

Edit the name or description of a simulation configuration.

### Component configuration

The following routes should be available for every component. We'll use the `fault-injection` for now.

#### `GET /component/fault-injection?simulation=simulation_id`

Get all configurations of the fault injection connected to a user and a simulation if wanted.

#### `PUT /component/fault-injection`

Create a new instance of the fault injection component. It needs the id of the connected simulation in the body. It returns the id related to the component.

#### `GET /component/fault-injection/:id`

Get all information about a simulation, including connected component and run configurations.

#### `DELETE /component/fault-injection/:id`

Delete a configuration of a fault injection component instance, including the connection to the simulation.

#### `PATCH /component/fault-injection/:id`

Edit the configuration values of an instance of the fault injection component.

#### Special for data science component: `GET /component/data-science/:id/result?run=run_id`

Return the results of the data science component given an id of a completed run. We'll change the name of the component and add query parameters.

### Simulation run configuration

#### `GET /run?simulation=simulation_id`

Get all simulation runs connected to a user and connected to a simulation configuration if wanted.

#### `PUT /run`

Create and starts a new run given a simulation configuration. Returns id connected to the run to collect results later.

#### `GET /run/:id`

Return information about the run, e.g., the progress.

#### `DELETE /simulation/:id`

Delete a run and the connected results. If the run is still running, it'll cancel it.

## API Definition (OpenAPI3)

*IN PROGRESS*