# ORM & (de)serialization

## Peewee
We use Peewee as ORM. You can find a Quick Start Guide [here](https://docs.peewee-orm.com/en/latest/peewee/quickstart.html).

### Migration
Migration can be achived with [peewee_migrate](https://github.com/klen/peewee_migrate).

## Marshmallow
Marshmallow is a (de)serializatiion library. It can cast objects to json and back. [Here](https://marshmallow.readthedocs.io/en/stable/quickstart.html) you can find the guide. We'll use it to validate the request bodies.

## Demo

HINT: We don't use the marshmallow in the classes anymore!

You can find a repo [here](https://github.com/CR1337/flask-peewee-marshmallow-demo) where the usage of peewee in combination with marshmallow is explained in detail. There you also have a (rudamentary) frontend to craft requests against a Flask API that can manipulate the database. Please be sure to read the Readme!

## BaseModel
The BaseModel has the following attributes and methods:
```mermaid
classDiagram
    class BaseModel {
        +id: uuid
        +created_at: datetime
        +updated_at: datetime
        +from_dict(data: dict): BaseModel
        +to_dict(): dict
    }
```
`BaseModel` inherits from `peewee.Model` which provides the ORM functionality (e.g. `save`). `created_at` is automatically set at object creation. `updated_at` is automatically set whenever `save` or `create` are called.

If you want to use the BaseMmodel with serialization functionality, use the SerializableBaseModel. This is mostly important for the REST API component.




