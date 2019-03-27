# The Goal
Autonomous drive in the Szczesliwicki Park during day with seldom pedestrians and cyclists.

# What's needed
* GUI to:
    * enter target positions
    * start travel
    * stop travel
    * take over / release for autonomous
    * monitor sensors & execution plan in real time
* Initial localisation finding based on GPS (initial localization)
* Route finding based on Open Street Maps (cyclists ways)
    * input: (x1, y1), (x2, y2) - GPS coordinates
    * output: [(xi, yi)] - list of consequtive GPS waypoints
* High level path planner
    * input: (x1, y1), (x2, y2) - target GPS coordinate, and next point for optimal waypoint moving
    * output: [(xi, yi, fi)] - list of consecutive GPS waypoints distance of 0.5sec of travel (5 meters)
* MPC planner
    * input: [(xi, yi, fi){4}] - target GPS coordinate, and next point for optimal waypoint moving
    * output: [(motor-power, servo-power){63}] - 1 second forward optimal plan to minimize distance from planned points
