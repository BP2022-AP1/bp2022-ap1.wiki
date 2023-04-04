You can find the diagrams in the repository [visual-paradigm-diagrams](https://github.com/BP2022-AP1/visual-paradigm-diagrams/tree/main/diagrams).

# Abstract architecture

![Abstract Architecture](https://user-images.githubusercontent.com/45163503/227954209-0ed7cc9c-5487-4df1-a346-e96bb5038f47.svg)

The diagram shows the abstract architecture as component diagram.

## REST API

The REST API component handles and validates the incoming requests from users or the dashboard.

## SUMO

Framework for traffic simulation.

# Interaction of components

The interaction between components will be modeled as sequence diagrams.

## Start run
![PUT _run_simulation=simulation_id](https://user-images.githubusercontent.com/45163503/227144884-6957a997-6421-43da-9f03-f5ebbd98d971.svg)

## Stop run
![DELETE _run__id](https://user-images.githubusercontent.com/45163503/226667358-d17cfb5c-806f-47e6-9534-b34880936ec9.svg)

## Get progress of run
![GET _run__id](https://user-images.githubusercontent.com/45163503/227145354-c6c2e3b1-f473-43b8-aca9-3984164ce6df.svg)

## Get results from data science components
![GET _component_data-science__id_result_run=run_id](https://user-images.githubusercontent.com/45163503/226668474-cbfc3efb-7d33-4d30-8d0f-c6b88798d1cd.svg)

# Component interfaces

The component interfaces will be modeled as component diagram.

![Interfaces](https://user-images.githubusercontent.com/45163503/228814752-52c21b7a-3ccc-44da-886c-50454e2e2138.svg)

# Concrete architecture

The concrete architecture will be modeled as class diagram. Everybody is responsible to update their own interface-classes with [mermaid](https://mermaid.js.org/syntax/classDiagram.html).

## Implementor

The Implementor component contains the functions to execute the requested action. It initializes the Components for the Simulation and works with the TraCICommunicator to start the simulation.

```mermaid
classDiagram
  class IImplementor{
  }
```

## TraCICommunicator

It calls the DataScience module after the completion of the simulation.

```mermaid
classDiagram
  class ITraCICommunicator {
    +progress: float
    +sumo_running: bool
    -configuration: String
    -components
    -current_tick: int
    -max_tick: int

    +ITraciCommunictor(components: List[IComponent], max_tick: int, sumo_port: int, sumo_configuration: String)
    +add_component(IComponent)
    +start()
    +stop()
    -simulation_step()
  }
```

## DataScience

Evaluates the logged data and calculates data.

```mermaid
classDiagram
  class IAnalysisCalculator {
  }
  class IAnalysisResult {
  }
```

## Logger

Writes logs to the database.

```mermaid
classDiagram
  class ILogCreator {
    +spawn_train(train_id: int)
    +remove_train(train_id: int)
    +arrival_train(train_id: int, station_id: int)
    +departure_train(train_id: int, station_id: int)
    +create_fahrstrasse(fahrstrasse: any)
    +remove_fahrstrasse(fahrstrasse: any)
    +set_signal(signal_id: int, state_before: int, state_after: int)
    +inject_fault(injection_id: int, fault_type: int, injection_position: any, duration: int)
    +remove_fault(injection_id: int)
  }
  class ILogCollector {
  }
```

## FaultInjector

Inject faults into the Spawner or Interlocking to test the robustness of the simulation.

```mermaid
classDiagram
  Fault <-- FaultInjector
  Fault <|-- PlatformBlockedFault
  Fault <|-- TrackBlockedFault
  Fault <|-- TrackSpeedLimitFault
  Fault <|-- TrainCancelledFault
  Fault <|-- TrainPrioFault
  Fault <|-- TrainSpeedFault
  Fault <-- FaultConfig
  PlatformBlockedFault <-- PlatformBlockedFaultConfig
  TrackBlockedFault <-- TrackBlockedFaultConfig
  TrackSpeedLimitFault <-- TrackSpeedLimitFaultConfig
  TrainCancelledFault <-- TrainCancelledFaultConfig
  TrainPrioFault <-- TrainPrioFaultConfig
  TrainSpeedFault <-- TrainSpeedFaultConfig
  FaultConfig <|-- PlatformBlockedFaultConfig
  FaultConfig <|-- TrackBlockedFaultConfig
  FaultConfig <|-- TrackSpeedLimitFaultConfig
  FaultConfig <|-- TrainCancelledFaultConfig
  FaultConfig <|-- TrainPrioFaultConfig
  FaultConfig <|-- TrainSpeedFaultConfig


  class FaultInjector {
    +faults: list[Fault]
    add_fault(Fault)
    +next_tick(tick)
  }

  class Fault {
    +config: FaultConfig
    +inject_fault(component)
    +resolve_fault(component)
    +next_tick(tick)
  }

  class PlatformBlockedFault {
    +config: PlatformBlockedFaultConfig
  }

  class TrackBlockedFault {
    +config: TrackBlockedFaultConfig
  }

  class TrackSpeedLimitFault {
    +config: TrackSpeedLimitFaultConfig
  }

  class TrainCancelledFault {
    +config: TrainCancelledFaultConfig
  }

  class TrainPrioFault {
    +config: TrainPrioFaultConfig
  }

  class TrainSpeedFault {
    +config: TrainSpeedFaultConfig
  }

  class FaultConfig {
    +config: FaultConfig
    +inject_fault(component)
    +resolve_fault(component)
    +next_tick(tick)
  }

  class PlatformBlockedFaultConfig {
    +config: PlatformBlockedFaultConfig
  }

  class TrackBlockedFaultConfig {
    +config: TrackBlockedFaultConfig
  }

  class TrackSpeedLimitFaultConfig {
    +config: TrackSpeedLimitFaultConfig
  }

  class TrainCancelledFaultConfig {
    +config: TrainCancelledFaultConfig
  }

  class TrainPrioFaultConfig {
    +config: TrainPrioFaultConfig
  }

  class TrainSpeedFaultConfig {
    +config: TrainSpeedFaultConfig
  }
```

## Spawner

Spawns trains and people defined by a schedule, parameters or data from outside.

```mermaid
classDiagram
  class ISpawner {
    +config: SpawnerConfig
    +schedules: list[Schedule]
    +add_schedule(schedule: Schedule) -> int
    +remove_schedule(schedule_id: int)
  }
  class ISpawnerDisruptor {
    +block_schedule(schedule_id: int)
    +unblock_schedule(schedule_id: int)
  }
```

## Interlocking
I am unsure, if IInterlocking is needed, as the interlocking Component does not need to be ticked from outside, but can instead be called whenever a train enters a track_segment through the BP2022APInfrastructureProvider.

IInterlocking can be used to call next_tick in order for the interlocking controller to compute the next tick.

```mermaid
classDiagram
    IInterlockingDisruptor --> Route_Controller
    IRouteController <|-- Route_Controller
    class IInterlockingDisruptor {
        + insertTrackBroken(track)
    }
    class IRouteController{
        + set_spawn_route(train)
        + start_interlocking()
    }
```

## TraCIWrapper

Provides utility-functions to edit the simulation.

```mermaid
classDiagram
    ISimulationObject <|-- ISimulationTrain
    ISimulationObject <|-- ISimulationNode
    ISimulationNode <|-- ISimulationSignal
    ISimulationNode <|-- ISimulationSwitch
    ISimulationObject <|-- ISimulationTrack
    ISimulationObject <|-- ISimulationPlatform

    class ISimulationObject {
        +traci_id
        +update(updates: dict)
        +add_subscription() -> int
    }

    class ISimulationTrain {
        +current_track: ISimulationTrack
        +priority: int
        +position: tuple[float, float]
        +speed: float
        +max_speed: float
        +route: String
        +timetable: ITimetable
        +new(train_type: String, platform: ISimulationPlatform, timetable: ITimetable)
    }

    class ISimulationSignal {
        +state: Enum[Halt, Go]
    }

    class ISimulationNode {
        +position: tuple[float, float]
    }

    class ISimulationSwitch {
        +state: Enum[Left, Right]
    }

    class ISimulationTrack {
        +blocked: bool
        +speed_limit: float
    }

    class ISimulationPlatform {
        +edge: ISimulationEdge
        +station_name: String
        +platform_number: String
        +blocked: bool
    }

    class IInfrastructureProvider {
        -simulation: SimulationComponent
        +turn_point(yaramo_point: String, target_orientation: String)
        +set_signal_state(yaramo_signal: String, target_state: String)
        +tds_count_in_callback(callback: Callable)
        +tds_count_out_callback(callback: Callable)

    }

    class ISimulationObjectsUpdater {
        objects: List[ISimulationObject]
        trains: List[ISimulationTrain]
        signals: List[ISimulationSignal]
        switches: List[ISimulationSwitch]
        edges: List[ISimulationEdge]
        platforms: List[ISimulationPlatform]
        +nextTick(tick: int)
    }
```

# Database Class Diagram

The following diagram show the database schema. 

The classes `Track` and `Platform` are not part of the database. You can find the corresponding ids of the platform in an app configuration file and ids of the tracks in the SUMO-XML.

Please keep in mind that m:n relations are implemented as reference table.

```mermaid
classDiagram
    FaultConfiguration <|-- PlatformBlockedFaultConfiguration
    FaultConfiguration <|-- ScheduleBlockedFaultConfiguration
    FaultConfiguration <|-- TrainSpeedFaultConfiguration
    FaultConfiguration <|-- TrackSpeedLimitFaultConfiguration
    FaultConfiguration <|-- TrackBlockedFaultConfiguration
    FaultConfiguration <|-- TrainPrioFaultConfiguration

    Token -- SimulationConfiguration
    SimulationConfiguration "1" *-- "1" DataScienceConfiguration
    SimulationConfiguration "1" *-- "0..*" FaultConfiguration
    SimulationConfiguration "1" *-- "1" InterlockingConfiguration
    SimulationConfiguration "1" *-- "1" SpawnerConfiguration

    SimulationConfiguration "1" -- "0..*" Run
    Run "1" o-- "0..*" LogEntry
    DataScienceConfiguration "1" -- "?" DataScienceResult
    DataScienceResult "?" -- "1" Run

    SpawnerConfiguration "1" o-- "0..*" Schedule
    ScheduleBlockedFaultConfiguration "0..*" -- "1" Schedule

    TrackBlockedFaultConfiguration "0..*" -- "1" Track
    TrackSpeedLimitFaultConfiguration "0..*" -- "1" Track
    PlatformBlockedFaultConfiguration "0..*" -- "1" Platform

    class SimulationConfiguration {
        + id: UUID
        + description: String
    }

    class Token {
        + id: UUID
        + permission: String
        + name: String
        + hashedToken: String
    }

    class Run {
       + id: UUID
    }

    class LogEntry {

    }

    class DataScienceConfiguration {

    }

    class DataScienceResult {

    }

    class FaultConfiguration {

    }

    class PlatformBlockedFaultConfiguration {

    }

    class ScheduleBlockedFaultConfiguration {

    }

    class TrainSpeedFaultConfiguration {

    }

    class TrackSpeedLimitFaultConfiguration {

    }

    class TrackBlockedFaultConfiguration {

    }

    class TrainPrioFaultConfiguration {

    }

    class SpawnerConfiguration {

    }

    class ScheduleStrategy {
        + should_spawn(tick: int): bool
    }

    class RegularScheduleStrategy {
        + start_tick: int
        + frequency: int
    }

    ScheduleStrategy <|-- RegularScheduleStrategy
    Schedule <|-- TrainSchedule
    Schedule "1" o-- "0..*" ScheduleStrategy    

    class Schedule {
        + maybe_spawn(tick: int, traci_wrapper: ITraCiWrapper)
        + block()
        + unblock()
    }

    class TrainSchedule {
        + train_type: str
    }

    class TrainScheduleXSimulationPlatform {
        + simulation_platform_id: str
        + index: int
    }

    class InterlockingConfiguration {
        + dynamicRouting: Boolean
    }

    class Track {

    }

    class Platform {

    }
    
```

# Class types

## Configuration class

A configuration class contains information to initialize the functionality class. It inherits from the `BaseModel` in order to be saved to the database.

Pass an object of the configuration class the the according functionality class during the initialization.  

Please keep the OpenAPI3 definition, postman collections and the [database class diagram](https://github.com/BP2022-AP1/bp2022-ap1/wiki/Architecture#database-class-diagram) in sync with the configuration class. Ask Antony, if you need help.

## Functionality class

Interface to interact with as TraCICommunicator. Pass an object of the configuration class the the according functionality class during the initialization.  

## Interaction between classes

The following diagram shows a rough overview over the interaction between configuration classes (in this example `SpawnerConfiguration` and  functionality classes (in this case the component `Spawner` contains the class). 

![Initializing component](https://user-images.githubusercontent.com/45163503/228168313-10f6d4f6-f2fb-4b81-b7ed-bfca4afc3145.svg)

## Class Interfaces using Python Protocols

All class interfaces go into `src/interfaces.py`. The file content should look like this:

```python
from typing import Protocol
# maybe further imports but only from stdlib or 3rd party libs. For everything else use Protocols from this file

class IClassname1(Protocol):

    def method1(...):  # replace dots with parameters
        ...  # These dots can stay like this

    def method2(...):
        ...

class IClassname2(Protocol):

    def methodA(...):
        ...

    def methodB(...):
        ...

# And so on...
```

For all "type"-purposes you can use a Protocol instead of the real class like this:

```python
from src.interfaces import IClassname1

def print_result(thing: IClassname1):
    print(thing.method1())
```

Python's Protocol mechanism works with Duck typing. Therefore if you need **functionality** of the real class you also have to use the real class. For example when instantiating new objects:

```python
from src.interfaces import IClassname2

# This can of course also be imported
class Classname2:

    def methodA(...):
        ...

    def methodB(...):
        ...

def new_thing_fail() -> IClassname2:  # This type hint is ok
    return IClassname2()  # But this raises a TypeError because Protocols cannot be instantiated

def new_thing() -> IClassname2:
    return Classname2()  # This is the right way.
```

### Docstrings
To avoid duplication, docstrings will only be inside the real classes. Protocols will not have docstrings.

### Further Reading
[Building Implicit Interfaces in Python with Protocol Classes](https://andrewbrookins.com/technology/building-implicit-interfaces-in-python-with-protocol-classes/)

[PEP 544 – Protocols: Structural subtyping (static duck typing)](https://peps.python.org/pep-0544/)