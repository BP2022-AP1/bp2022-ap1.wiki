Welcome to the bp2022-ap1 wiki!

# Setup 

## Environment variables

We're using `dotenv` to load environment variables. We have three files that contain environment variables.
If you want to use an environment variable, please use them from `src/constants.py` or `tests/constants.py`. 

Import the dictionary `constants` from the file `constants.py` and select your wanted environment variable:

```python
from src.constants import constants
print(constants["DB_PASSWORD"])
```

:information_source: We'll probably load them into `os.environ` as soon as the flask application is initialized. 

You can find the documentation of `dotenv` here: [dotenv documentation](https://pypi.org/project/python-dotenv/).

### `.env.shared`

This file contains harmless environment variables.

### `.env.secret`

This file contains secret variables, that shouldn't be shared. It overrides variables from `.env.shared`.
Only variable declarations in `os.environ` override variables in `.env.secret`.

### `.env.test`

This file contains variables for the test environment.

## poe

We're using `poethepoet` to define some handy commands for development. When you're not using the poetry shell, you have to add a `poetry run` before every `poe`.

You can find the documentation of `poe` here: [poe documentation](https://github.com/nat-n/poethepoet)

### `poe format`

Run `poe format` to run `black` and `isort` to format the files.

### `poe lint`

Run `poe lint` to run linting tests on `/src` and `/tests`.

### `poe test`

Run `poe test` to run our testing framework.

### `poe ci`

Run `poe ci` to run formatting, linting and testing in preparation for a pull request.
