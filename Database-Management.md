By running `bin/db` you can manage the `dev` database and the `test` database.

## Running
Both databases run inside a docker container. To start one of these containers run `bin/db run dev` for the `dev` database or `bin/db run test` for the `test` database. The latter should not be necessary because executing `bin/test` will automatically run the `test` database, drop and recreate all its tables, run the tests and then stop the database container again. 

Both databases will be available at localhost:5432.

ATTENTION: Only one database can run at the same time. Therefore the `dev` database have to be stopped before running tests!

## Stopping
You can stop the `dev` database by running `bin/db stop dev` and the `test` database by running `bin/db stop test`. Again, the latter should not be necessary.

## Creation
If you have started a database for the first time, you need to create its tables. By running `bin/db create` the tables of the currently running database will be created.

## Dropping
You can drop all tables of the existing database by executing `bin/db drop`.

## Recreating
By running `bin/db recreate` all tables of the currently running database will be dropped and then created again.

## Migration
To create a migration for the currently running database execute `bin/db migration create <NAME>` where `<NAME>` is an arbitrary name given by you. 

You can find the migration file in `db/local/migrations`. You need to implement the changes to the database there (added models, added rows, removed rows, ...). Inside the file are helpful comments. 

Afterwards you can run the migration with `bin/db migration run <NAME>`.

By running `bin/db migration run ALL` you can run all unapplied migrations.

## Rollback
You can rollback the last migration with `bin/db rollback`.
