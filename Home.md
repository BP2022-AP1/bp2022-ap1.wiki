Welcome to the bp2022-ap1 wiki!

# Setup 

## Environment variables

We're loading public environment variables with docker compose and secret ones with poe.

We have four files that contain environment variables.

### `.env.shared`

This file contains harmless public environment variables. They are used by every deployment (test, dev, prod) but can be overriden.

### `.env.test`

This file contains public environment variables for the test environment.

### `.env.dev`

This file contains public environment variables for the dev environment.

### `.env.secret`

This file contains secret variables for the production environment, that shouldn't be shared. It overrides variables from `.env.shared`, `.env.shared` and `os`.

### Important environment variables

- `DISABLE_CELERY` - This variable disables running the simulation in a celery worker and enables the GUI representation of the simulation
- `SUMO_DELAY` - This variable edits the delay time for the GUI representation of the simulation, enabled by `DISABLE_CELERY`.

## poe

We're using `poethepoet` to define some handy commands for development. When you're not using the poetry shell, add a `poetry run` before every `poe`.

You can find the documentation of `poe` here: [poe documentation](https://github.com/nat-n/poethepoet)

### `poe format`

Run `poe format` to run `black` and `isort` to format the files.

### `poe lint`

Run `poe lint` to run linting tests on `/src` and `/tests`.

### `poe test`

Run `poe test` to run our testing framework and starting the test database. It uses `poe test-deps` to run the container needed for testing.

### `poe test-deps`

Run `poe test-deps` to run the needed container for tests. These are the test database, a celery-worker, and a redis database.

### `poe ci`

Run `poe ci` to run formatting, linting and testing in preparation for a pull request.

### `poe db`

Run `poe db` to run helper functions for the development and production database. See more about it in [Database Management](https://github.com/BP2022-AP1/bp2022-ap1/wiki/Database-Management)

### `poe db-test`

Run `poe db-test` to run helper functions for the test database. See more about it in [Database Management](https://github.com/BP2022-AP1/bp2022-ap1/wiki/Database-Management)

### `poe dev`

Run `poe dev` to start the database, a celery-worker, a redis database, and the development server.

### `poe prod`

Run `poe prod` to start the database, celery-worker, a redis database, and the waitress production server.

## Dependency groups

### main

A main dependency has a direct impact to the product and user.

### dev

A dev dependency doesn't directly impact the product, e.g., linting or command definition.

## Ports

If you run `poe prod`, you can access the endpoint at port 8090.
If you run `poe dev`, you can access the endpoint at port 5010.
The celery-worker is not available outside of docker. But you can the redis database with the celery client at port 5432.

# Running the Simulation with a graphical output (`sumo-gui`)

This process is relatively manual. Please follow the steps below:

1. edit `src/api/run.py`, so that the post request to the create_run route does not need a token:

```python
@bp.route("/run", methods=["post"])
# @token_required()
def create_run(token=None):
    """Create a run"""
    schema = schemas.RunConfiguration()

    body = parser.parse(schema, request, location="json")

    return impl.run.create_run(body, token)
```

2. Start the database docker container using this command: `docker compose -f docker-compose.yaml -f docker-compose.dev.yaml up postgresql`
3. If you haven't used the database before (or if the schema is outdated), run `poetry run poe db create` or `poetry run poe db recreate`
4. Open another terminal and run `poetry run poe gui`
5. Open yet another terminal and run `poetry run poe insert-config`, keep track of the identifier after the *simulation configuration: *
6. Run the following command, but replace the *<<uuid>>* with the *simulation configuration* id from the step before `curl -X POST http://localhost:5000/run -H 'Content-Type: application/json' -d '{"simulation_configuration": "<<uuid>>"}'`