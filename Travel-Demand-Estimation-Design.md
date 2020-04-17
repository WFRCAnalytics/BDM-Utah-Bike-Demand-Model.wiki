Starts with the idea of an incremental logit model.  An incremental logit assumes a fixed number of trips and allocates trips between alternatives, which in this case are modes (bike, walk, motorized).  The model runs at the zone-to-zone level, which will be microzones in this case.  

```
build_bike_trips = total_trips * [
  (base_bike_trips * exp(build_utility - base_utility) / 
  (base_other_trips + base_bike_trips * exp(build_utility - base_utility) ]
```

## Start with the AMBAG incremental logit bike demand model
  - Runs at the zone-to-zone level
  - Requires zone-to-zone trips
  - Required zone-to-zone utilities by mode
  - Input network variables:
    - walk distance 
    - bike generalized cost route utility
      - distance
      - distance on bike lanes
      - distance on bike routes
      - distance on arterials without bike lanes
      - distance on bike paths
      - number of turns
      - total gain in elevation      
    - walk, bike intrazonal trip flag
    - motorized route utility (travel time)
    - alternative specific constants by trip purpose and income

## Estimating zone-to-zone travel demand
  - dd