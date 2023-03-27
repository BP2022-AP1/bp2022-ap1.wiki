You can find the diagrams in the repository [visual-paradigm-diagrams](https://github.com/BP2022-AP1/visual-paradigm-diagrams/tree/main/diagrams).

# Abstract architecture

![Abstract Architecture](https://user-images.githubusercontent.com/45163503/227899943-c1ac3b82-c3ef-4fe5-9bba-9c7703371eca.svg)

The diagram shows the abstract architecture as component diagram.

## REST API

The REST API component handles and validates the incoming requests from users or the dashboard.

## Implementor

The Implementor component contains the functions to execute the requested action. It initializes the Components for the Simulation and works with the TraCICommunicator to start the simulation.

## TraCICommunicator

The TraCICommunicator starts and stops the simulation and orchestrates the components. It calls the DataScience module after the completion of the simulation.

## DataScience

Evaluates the logged data and calculates data.

## Logger

Writes logs to the database.

## FaultInjector

Inject faults into the Spawner or Interlocking to test the robustness of the simulation.

## Spawner

Spawns trains and people defined by a schedule, parameters or data from outside.

## Interlocking

*IN PROGRESS*

## TraCIWrapper

Provides utility-functions to edit the simulation.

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

![Interfaces](https://user-images.githubusercontent.com/45163503/227899997-d63c3d72-dbbc-42dd-81fe-f9eadf442abc.svg)

# Concrete architecture

The concrete architecture will be modeled as class diagram.

*IN PROGRESS*