# Component Lifecycle

## Classes

### Configuration class

A configuration class contains information to initialize the functionality class. It inherits from the `BaseModel` in order to be saved to the database.

Pass an object of the configuration class the the according functionality class during the initialization.  

Please keep the OpenAPI3 definition, postman collections and the [database class diagram](https://github.com/BP2022-AP1/bp2022-ap1/wiki/Architecture#database-class-diagram) in sync with the configuration class. Ask Antony, if you need help.

### Functionality class

Interface to interact with as TraCICommunicator. Pass an object of the configuration class the the according functionality class during the initialization.  

## Interaction between classes

The following diagram shows a rough overview over the interaction between configuration classes (in this example `SpawnerConfiguration` and  functionality classes (in this case the component `Spawner` contains the class). 

![Initializing component](https://user-images.githubusercontent.com/45163503/228168313-10f6d4f6-f2fb-4b81-b7ed-bfca4afc3145.svg)
