Welcome to the bp2022-ap1 wiki!

# Setup 

## Environment variables

We're using poe to load environment variables.

We have three files that contain environment variables.

### `.env.shared`

This file contains harmless environment variables. It overrides variables from `os`.

### `.env.secret`

This file contains secret variables, that shouldn't be shared. It overrides variables from `.env.shared` and `os`.

### `.env.test`

This file contains variables for the test environment. It overrides variables from `os`.

## poe

We're using `poethepoet` to define some handy commands for development. When you're not using the poetry shell, you have to add a `poetry run` before every `poe`.

You can find the documentation of `poe` here: [poe documentation](https://github.com/nat-n/poethepoet)

### `poe format`

Run `poe format` to run `black` and `isort` to format the files.

### `poe lint`

Run `poe lint` to run linting tests on `/src` and `/tests`.

### `poe test`

Run `poe test` to run our testing framework and starting the test database.

### `poe ci`

Run `poe ci` to run formatting, linting and testing in preparation for a pull request.

### `poe db`

Run `poe db` to run helper functions for the development and production database. See more about it in [Database Management](https://github.com/BP2022-AP1/bp2022-ap1/wiki/Database-Management)

### `poe db-test`

Run `poe db-test` to run helper functions for the test database. See more about it in [Database Management](https://github.com/BP2022-AP1/bp2022-ap1/wiki/Database-Management)

Run `poe dev` to start the database and run the development server.

### `poe prod`

Run `poe prod` to start the database, celery and the waitress production server.

## Dependency groups

### main

A main dependency has a direct impact to the product and user.

### dev

A dev dependency doesn't directly impact the product, e.g., linting or command definition.

## Ports

If you run `poe prod`, you can access the endpoint at port 8090.
If you run `poe dev`, you can access the endpoint at port 5010.