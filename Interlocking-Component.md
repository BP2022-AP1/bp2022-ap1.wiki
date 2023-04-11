# Architecture

I am unsure, if IInterlocking is needed, as the interlocking Component does not need to be ticked from outside, but can instead be called whenever a train enters a track_segment through the BP2022APInfrastructureProvider.

```mermaid
classDiagram
    IInterlockingDisruptor --> RouteController
    IRouteController <|-- RouteController
    RouteController --> Router
    RouteController --> InterlockingConfiguration
    RouteController --> Interlocking
    RouteController --> ISimulationTrain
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
    class IInterlockingDisruptor {
        + insertTrackBroken(track)
    }
    class IRouteController{
        + set_spawn_route(train)
        + start_interlocking()
    }
    class InterlockingConfiguration{
        + dynamicRouting: Boolean
    }
    class RouteController{
        + check_if_new_fahrstrasse_is_needed(train, track_segment_id)
        + check_all_fahrstrassen_for_failures()
    }
    class Router{
        + get_route(start_track_segment_id, end_track_segment_id)
    }
    class BP2022APInfrastructureProvider{
        + train_drove_on_track(train_id, track_segment_id)
    }
```

# Relationships between data models

```mermaid
classDiagram
    Route --> Signal
    Signal --> Track
    Track --> Point
    class Route{
        +yaramo_route
        +id = "route_{yaramo_route.start_signal.name,upper()}-{yaramo_route.end_signal.name,upper()}
        +start_signal
        +end_signal
        +tracks : []
    }
    class Signal{
        +yaramo_signal
        +state = "halt"/"go"
        +track
    }
    class Track{
        +yaramo_edge
        +base_track_id = yaramo_edge.uuid[-5:]
        +state : dict --> "{self.base_track_id}-{signal_index}" = "free"/"halt"/"go"
        +signals : []
        +lengths : dict --> segment_id = segment_length
        +left_point
        +right_point
    }
    class Point{
        +yaramo_node
        +point_id = yaramo_node.uuid[-5:]
        +head
        +left
        +right
        +is_point
        +state = "free"/"reserved"
        +orientation = "undefined"/"left/"right"
    }
```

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