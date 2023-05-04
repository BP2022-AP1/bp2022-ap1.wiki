# Architecture

```mermaid
classDiagram
    IInterlockingDisruptor --> RouteController
    RouteController --> Router
    RouteController --> InterlockingConfiguration
    RouteController --> Interlocking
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
    class InterlockingConfiguration{
        + dynamicRouting: Boolean
    }
    class IInterlockingDisruptor {
        + insert_track_blocked(track: Track)
        + insert_track_unblocked(track: Track)
        + insert_platform_blocked(platform: Platform)
        + insert_platform_unblocked(platform: Platform)
        + insert_track_speed_limit_changed(track: Track)
        + insert_train_max_speed_changed(train: Train)
        + insert_train_priority_changed(train: Train)
    }
    class RouteController{
        + set_spawn_route(start_track: Track, end_track: Track) -> str
        + maybe_set_fahrstrasse(train: Train, track: Track)
        + set_fahrstrasse(train: Train, track: Track)
        + maybe_free_fahrstrasse(track: Track)
        - free_fahrstrasse(route: Route)
        - get_interlocking_route_for_track(track: Track) -> Route
        + check_all_fahrstrassen_for_failures()
    }
    class Router{
        + get_route(start_track_segment_id, end_track_segment_id)
    }
    class InfrastructureProvider{
        + turn_point(yaramo_point, target_orientation)
        + set_signal_state(yaramo_signal, target_state)
        + set_tds_count_in_callback(tds_count_in_callback)
        + tds_count_in(track_segment_id)
        + set_tds_count_out_callback(tds_count_out_callback)
        + tds_count_out(track_segment_id)
    }
    class SumoInfrastructureProvider{
        + turn_point(yaramo_point, target_orientation)
        + set_signal_state(yaramo_signal, target_state)
        + train_drove_onto_track(train: Train, edge: Edge)
        + train_drove_off_track(edge: Edge):
    }
```

# MoSCoW

### Must have:

- [x] set fahrstrassen when a train enters a new track_segment
- [x] set fahrstrassen when called (for the first fahrstrasse)
- [x] set fahrstrassen according to schedule (route correctly)
- [ ] routing algorithm that avoids deadlocks

### Should have:

- [ ] make cargo trains have priority over passenger trains
- [ ] reevaluate routes when a fault gets inserted

### Could have:

- [ ] static routing algorithm, that has good performance through precalculating routes or caching
- [ ] consider how to realistically set fahrstrassen as a human would do it

### Won't have:

- [ ] dynamic routing algorithm, that takes into consideration where other trains are driving and how that may affect travel times along different routes

# Relationships between data models

![Data models](https://user-images.githubusercontent.com/50149435/231407719-2237557b-a18a-4b0e-af30-138ee33724f0.svg)

[Link](https://lucid.app/lucidchart/1cc49f9c-e879-4ea5-9c1e-544467fc6c61/edit?viewport_loc=2259%2C86%2C3414%2C1571%2C0_0&invitationId=inv_e71f8ee0-a4ab-4f18-a597-447e79f856c6) to the Lucidchart (view only).

# Domain questions

- How much distance needs to be between two trains?
   - One block section?
   - More?
- What needs to be given so that a train can enter a block section?
- How far are Fahrstrassen set?
   - fully from platform to platform?
   - from signal to signal?
   - from switch to switch?
- Are block sections set to free as soon as the train leaves the control area?
- When do trains not run on the right track?