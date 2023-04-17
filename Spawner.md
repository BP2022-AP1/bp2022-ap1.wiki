## Class Diagram for Spawner, Schedules and SchduleStrategies

```mermaid
classDiagram
    class BaseModel {
        <<abstract>>
        +id: uuid
        +created_at: datetime
        +updated_at: datetime
        +save()
        +from_dict(data: dict): BaseModel
        +to_dict(): dict
    }
    BaseModel <|-- SpawnerConfiguration
    class SpawnerConfiguration {
    }
    BaseModel <|-- SpawnerConfigurationXSchedule
    SpawnerConfiguration <-- SpawnerConfigurationXSchedule : has
    ScheduleConfiguration <-- SpawnerConfigurationXSchedule : has
    class SpawnerConfigurationXSchedule {
        +schedule_configuration_id: uuid
        +spawner_configuration_id: uuid
    }
![image](https://user-images.githubusercontent.com/62649536/232507376-a0945c1a-9fd1-4606-84d5-af0ea56d8938.png)

    class Component {
        <<abstract>>
        +logger: Logger
        +priority: int
        +next_tick(tick: int)
    }
    Component <|-- Spawner
    class ISpawnerDisruptor {
        <<interface>>
        +block_schedule(schedule_id: uuid)
        +unblock_schedule(schedule_id: uuid)
    }
    ISpawnerDisruptor <|-- Spawner : implements
    class Spawner {
        +traci_wrapper: ITraCiWrapper
        +get_schedule(schedule_id: uuid) -> Schedule
    }

    BaseModel <|-- ScheduleConfiguration
    class ScheduleConfiguration {
        +schedule_type: str
        +strategy_type: str
        +strategy_start_tick: int
        +strategy_end_tick: int
        +train_schedule_train_type: str
        +regular_strategy_frequency: int
        +random_strategy_trains_per_1000_ticks: float
        +random_strategy_seed: int
    }
    BaseModel <|-- ScheduleConfigurationXSimulationPlatform
    ScheduleConfiguration <-- ScheduleConfigurationXSimulationPlatform : has
    class ScheduleConfigurationXSimulationPlatform {
        +schedule_configuration_id: uuid
        +simulation_platform_id: uuid
        +index: int
    }

    Spawner o-- "n" Schedule : _schedules
    ScheduleConfiguration <-- Schedule : created_from
    class Schedule {
        <<abstract>>
        +id: uuid
        +from_schedule_configuration(schedule_configuration: ScheduleConfiguration): TrainSchedule
        +maybe_spawn(tick: int, traci_wrapper: ITraCiWrapper)
        +block()
        +unblock()
    }
    Schedule *-- "1" ScheduleStrategy : strategy
    ScheduleConfiguration <-- ScheduleStrategy : created_from
    class ScheduleStrategy {
        <<abstract>>
        +start_tick
        +end_tick
        +from_schedule_configuration(schedule_configuration: ScheduleConfiguration): ScheduleStrategy
        +should_spawn(tick: int): bool
    }

    Schedule <|-- TrainSchedule
    class TrainSchedule {
        +train_type: str
        +platform_ids: list[uuid]
    }

    ScheduleStrategy <|-- RegularScheduleStragegy
    class RegularScheduleStragegy {
        +frequency: int
    }

    ScheduleStrategy <|-- RandomScheduleStrategy
    class RandomScheduleStrategy {
        +trains_per_1000_ticks: float
    }
```

## Spawner

## Schedule

### TrainSchedule

### PersonSchedule

## ScheduleStrategy

### RegularScheduleStrategy

### RandomScheduleStrategy

### DemandScheduleStrategy

## SpawnerConfiguration