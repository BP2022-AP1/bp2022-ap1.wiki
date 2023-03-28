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

![Interfaces](https://user-images.githubusercontent.com/45163503/227954296-c848af64-8dbe-4a52-a501-c3ceba6c6799.svg)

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
  }
  class ILogCollector {
  }
```

## FaultInjector

Inject faults into the Spawner or Interlocking to test the robustness of the simulation.

```mermaid
classDiagram
  FaultInjector <-- IFaultInjector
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
    +next_tick(tick)
  }

  class IFaultInjector {
    +next_tick(tick)
    +create()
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
  }
  class ISpawnerRestrictor {
  }
```

## Interlocking
I am unsure, if ISimulationObjects is needed, as it would only be used to manipulate attributes of trains, which are already given from the BP2022APInfrastructureProvider. Also in this version there is no IInterlocking, because the interlocking Component does not need to be ticked from outside, but can instead be called whenever a train enters a track_segment through the BP2022APInfrastructureProvider.

```mermaid
classDiagram
    IInterlockingRestrictor --> RouteController
    RouteController --> Router
    RouteController --> Interlocking
    RouteController --> ISimulationObjects
    Interlocking <--> BP2022APInfrastructureProvider
    RouteController <-- BP2022APInfrastructureProvider
    InfrastructureProvider <|-- BP2022APInfrastructureProvider
    class Interlocking{
        + prepare(yaramo_topoloy)
        + reset()
        + print_state()
        + set_route(yaramo_route)
        + free_route(yaramo_route)
    }
    class InfrastructureProvider{
        + turn_point(yaramo_point, target_orientation)
        + set_signal_state(yaramo_signal, target_state)
        + set_tds_count_in_callback(tds_count_in_callback)
        + tds_count_in(track_segment_id)
        + set_tds_count_out_callback(tds_count_out_callback)
        + tds_count_out(track_segment_id)
    }
    class IInterlockingRestrictor{
        + insertTrackBroken()
    }
    class RouteController{
        + checkIfNewFahrstrasseIsNeeded(train, track_segment_id)
        + checkAllFahrstrassenForFailures()
    }
    class Router{
        + getRoute(start_track_segment_id, end_track_segment_id)
    }
    class BP2022APInfrastructureProvider{
        + tds_count_in(train, track_segment_id)
    }
```

## TraCIWrapper

Provides utility-functions to edit the simulation.

```mermaid
classDiagram
  SimulationObject <|-- Train
  SimulationObject <|-- Signal
  SimulationObject <|-- Edge
  SimulationObject <|-- Switch

  note for InfrastructureProvider "yaramo_* is the yaramo uuid\ntarget_orientation is one of 'left', 'right'\ntarget_state is on of 'halt', 'go'"

  class SimulationObject {
    +traci_id: String
    +update(updates: Dict)
    +add_subscriptions()
  }

  class Train {
    +track: Edge
    +position: Tuple[Float, Float]
    +speed: Float
    +route: String
    +max_speed: Float
    +timetable: Timetable
    +new(name: String, route: String, vehicle_type: String, from_traci: bool = false)
  }

  class Signal {
    +state: String
  }

  class Edge {
    
  }

  class Switch {
    
  }

  class InfrastructureProvider{
    -simulation: SimulationComponent
    +turn_point(yaramo_point: String, target_orientation: String)
    +set_signal_state(yaramo_signal: String, target_state: String)
    +tds_count_in(track_segment_id: String)
    +tds_count_out(track_segment_id: String)
  }

  class SimulationComponent {
    +trains: List[Train]
    +signals: List[Signal]
    +edges: List[Edge]
    +simulation_objects: List[SimulationObject]
    +next_tick(tick: int)
  }
```

# Database Class Diagram

```mermaid

```