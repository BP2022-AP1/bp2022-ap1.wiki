In the Dashboard all relevant simulation results will be displayed. To get a better overview of all the results Grafana is seperated into three dashboards. In the first one all information about one run can be viewed, in the second one all information about all runs of a config will be displayed, and in the third dashboard you are able to see a comparison of multiple configurations.

## Run based Dashboard

### Annotations

#### Faults

All faults will be annotated in timeseries diagrams. Faults will be marked by a red line and a title specifying the type.

#### Train Spawns

All train spawns will be annotated in timeseries diagrams. Train spawns will be marked by a red line a title specifying the train id.

### Time

#### Verkehrsleistung akkumuliert

Shows the accumulated Verkehrsleistung over a period of time with all injected faults.

#### Verkehrsleistung momentan

Shows the Verkehrsleistung over a period of time for the last 60 seconds with all injected faults.

#### Coal Demand

Shows the graphs for coal demand of all demand schedules associated with the given run id.

### Scalar

#### Verkehrsmenge

Shows the Verkehrsmenge for the entire run.

#### Verkehrsleistung

Shows the Verkehrsleistung for the entire run.

## Config Based Dashboard

### Annotations

#### Coal Train Spawns

All coal train spawns will be annotated in timeseries diagrams. Train spawns will be marked by a red line a title specifying the corresponding demand schedule configuration id.

### Time

#### Arrival and Departure Time Window over Time

Returns the arrival and departure window sizes over time by a given config id.

#### Verkehrsleistung

Shows the average Verkehrsleistung for all runs of the config for a period of time.

#### Coal Demand

Shows the graphs for coal demand of all demand schedules associated with the given config id.

### Scalar

#### Average Arrival & Departure Window Sizes

Shows the average Arrival & Departure Window Sizes for the entire simulation.

#### Arrival Time Window

Shows the arrival time windows for all station and trains.

#### Departure Time Window

Shows the departure time windows for all station and trains.

#### Verkehrsleistung Zugkilometer pro Stunde

Shows the distribution of Verkehrsleistung of each run in a histogram.

#### Verkehrsmenge Zugkilometer

Shows the distribution of Verkehrsmenge of each run in a histogram.

## Multi Config Based Dashboard

### Scalar

#### Arrival Time Windows

Compares the arrival time windows of runs of multiple configurations.

#### Departure Time Windows

Compares the departure time windows of runs of multiple configurations.

#### Verkehrsmenge

Compares the Verkehrsmenge of runs of multiple configurations.

#### Verkehrsleistung

Compares the Verkehrsleistung of runs of multiple configurations.