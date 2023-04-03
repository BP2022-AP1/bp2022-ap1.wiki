On this page all available logging functions should be explained and when they need to be used.

## Train spawn
This function should be called when a train is beeing spawned. This should include a train identifier, the type of train, the route (if not specified by schedule), and the position.

## Train removal
This function should be called when a train is beeing removed. This should include a train identifier, the type of train, and the position.

## Train arrives at station
This function should be called when a train arrives at a station. This should include a train identifier, the type of train, and the station identifier, maybe platform (?).

## Train departs from station
This function should be called when a train departes from a station. This should include a train identifier, the type of train, and the station identifier, maybe platform (?).

## Fahrstrasse formed
This function should be called when a Fahrstrasse is beeing formed. This should include the definition of the Fahrstrasse.

## Fahrstrasse dissolved
This function should be called when a Fahrstrasse is beeing dissolved. This should include the definition of the Fahrstrasse.

## Set signal
This function is beeing called when setting a signal or changing its state. This should include the signal identifier, the state before and the state after the change.

## Fault injection
This function should be called when injecting a fault into the simulation. This should include (the injection id), type of injection, position of injection, duration and some information if required. (Maybe adapt later)

## Fault removal
This function should be called when removing a fault from the simulation. This should reference the injection id, that was removed.