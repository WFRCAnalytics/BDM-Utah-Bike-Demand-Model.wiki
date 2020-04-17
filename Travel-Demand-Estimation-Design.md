## Incremental logit bike demand model
  - Runs at the zone-to-zone level
  - Runs for bike, walk, and motorized (auto) trips
  - Example equation
```
build_bike_trips = total_trips * [
  (base_bike_trips * exp(build_utility - base_utility) / 
  (base_other_trips + base_bike_trips * exp(build_utility - base_utility) ]
```

## AMBAG incremental logit bike demand model
  - Runs at the zone-to-zone level
  - Input variables:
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
