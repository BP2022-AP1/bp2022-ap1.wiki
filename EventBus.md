Here I present two alternatives for an Event Bus system. The first called "Hijacking the Logger" is easier to integrate into the existing architecture but it is not a architecturally clean solution. The second alternative called "More Indirection" is cleaner but more work.

No matter the alternative all event consuming objects should be able to register callbacks for specific event types. These callbacks should then be called when such an event is logged. The registration returns a handle that can be used for unregistration later.

```mermaid
sequenceDiagram
    activate EventConsumer
    EventConsumer->>+EventBus: register_callback(callback, event_type)
    EventBus-->>-EventConsumer: handle
    deactivate EventConsumer
```

```mermaid
sequenceDiagram
    activate EventConsumer
    EventConsumer->>+EventBus: unregister_callback(handle)
    EventBus-->>-EventConsumer:  
    deactivate EventConsumer
```

## Hijacking the Logger

```mermaid
classDiagram
    class BaseModel {
        <<abstract>>
    }
    class LogEntry {
        <<abstract>>
        +save()
    }
    class Logger {
        +log(*args, **kwargs)
    }
    class Component {
    }
    class EventBus {
        <<singleton>>
        +callbacks: list[tuple[callable[[LogEntry], None], Type[LogEntry]]]
        +register_callback(callback: callable[[LogEntry], None], entry_type: Type[LogEntry]): UUID
        +unregister_callback(handle: UUID)
        +notify(entry: LogEntry)
    }
    class EventConsumer {
        +event_handle: UUID
        +on_event(entry: LogEntry)
    }

    Logger <-- Component: logs event
    LogEntry <-- Logger: creates
    BaseModel <|-- LogEntry
    EventBus <-- LogEntry: notifies
    EventBus <-- EventConsumer: (un)registers callbacks
    EventConsumer <-- EventBus: notifies
```

```mermaid
sequenceDiagram
    activate Component
    Component->>+Logger: log(*args, **kwargs)
    Logger->>+LogEntry: create(*args, **kwargs)
    LogEntry->>+LogEntry: save()
    LogEntry->>+EventBus: notify(self)
    EventBus->>+EventConsumer: on_event(entry)
    EventConsumer-->>-EventBus:      
    EventBus-->>-LogEntry:  
    LogEntry-->>-Logger:  
    deactivate LogEntry 
    Logger-->>-Component:  
    deactivate Component
```

## More Indirection

```mermaid
classDiagram
    class ILogger {
        <<abstract>>
        +log(*args, **kwargs)
    }
    class Logger {
    }
    class EventBus {
        <<singleton>>
        +callbacks: list[tuple[callable[[Event], None], EventType]]
        +register_callback(callback: callable[[Event], None], event_type: EventType): UUID
        +unregister_callback(handle: UUID)
    }
    class EventType {
        <<enum>>
    }
    class Event {
    }
    class EventConsumer {
        +event_handle: UUID
        +on_event(event: Event)
    }
    class EventDistributor {
    }
    class Component {
    }

    ILogger <|-- Logger
    ILogger <|-- EventBus
    ILogger <|-- EventDistributor
    EventDistributor "" o-- "n" ILogger
    Component "" *-- "1" EventDistributor
    Event "" *-- "1" EventType
    Event <-- EventBus: creates
    EventBus <-- EventConsumer: (un)registers callbacks
    EventConsumer <-- EventBus: notifies
```

```mermaid
sequenceDiagram
    activate Component
    Component->>+EventDistributor: log(*args, **kwargs)
    EventDistributor->>+Logger: log(*args, **kwargs)
    Logger-->>-EventDistributor:  
    EventDistributor->>+EventBus: log(*args, **kwargs)
    EventBus->>+Event: __init__(*args, **kwargs)
    Event-->>-EventBus: self
    EventBus->>+EventConsumer: on_event(event)
    EventConsumer-->>-EventBus:  
    EventBus-->>-EventDistributor:  
    EventDistributor-->>-Component:  
    deactivate Component
```