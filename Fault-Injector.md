## Possible types of injected faults that affect:
* Tracks
   * blocked
   * speed limit changed
   * switch is fixed
* Trains
   * stopped
   * speed
   * (person capacity)
   * no departure at all (this is done by blocking a schedule)
   * changed prio
* Stations
   * platforms blocked
   * stop not possible
   * different platform than usual

## Common attributes all faults share
* fault ID
* start time
* end time
* affected element
* component
* (optional) textual description

## Different fault types
The faults are injected by means of Double Dispatch. This avoids the need to use a few fault types that require common attributes.

## JSON schema for the input of fault types
```JSON
{
    "faultID": "integer"
    "startTick": "integer"
    "endTick": "integer"
    "affectedElementID": "integer"
    "description": "string"
    "typeSpecific": {
        "specific1": "specifcType1"
        "specific2": "specifcType2"
        ...
    }
}
```

