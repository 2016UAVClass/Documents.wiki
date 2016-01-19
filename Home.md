# Requirements

Pick up trap and carry trap safely
- regardless of orientation
- confirmation of trap retrieval
- device to hold trap
- UAV attach self to trap (specification - hook on trap)

Locate trap precisely
- localization
- Communication between trap and UAV that is independent of vehicle orientation
- (Specification - active sensing, bluetooth - scheduled communication for battery efficiency)
 - (specification - fiduciary markers to facilitate)

Release trap

Fly 
- with and without payload
- Determine UAV's range with and without payload
- Avoid other vehicles/obstacles in the air

Subdivide area into zones to place traps
- find safe landing spots (Specification - ML to determine what is safe)
- good trap locations, where are the mosquitos
- decision support for trap location selection
  - (Specification - with learning to autonomously select locations)
  - where do the mosquitos live
- communication to efficiently cover the area

Ground control station
- set waypoints
- pathfinding for safe flight through obstacles (SLAM)
- stream selected data to ground station

System monitoring for status
- continuous logging (specification - black box)

Failsafe for inevitable software failure
- Graceful UAV failure - hardware
- Graceful software failure and recovery during flight
- Method to avoid vehicle loss from rapid vehicle drop (Specification - parachute for safe landing in extreme failure)
  - rapid drop

Automatic return to home in error cases
- out of range for battery level
- loss of control
- loss of communication

Security for trap/quad system (Keep people from messing with it)
- system for locating the UAV when it crashes (in case of failure)

(Specification - REALLY SICK FLAME DETAILING)

Environmental hardening
- Fly in the rain/water (light rain)
- Trees and branches - hanging obstructions
- Different levels of ambient light (may get transferred sensors)
- Wind gusts

Perform Safe flight - Sensors
- wind
- weather
- Trap should not impede sensor and hardware performance
- with and without trap
  - how does trap pickup affect flight characteristics
- fine sensing for smaller but deadly obstacles
- actually avoid the obstacle
- avoid certain areas based on a priori observations
- Environment map/satellite to determine how to reach locations
- Program no fly zones

Deployment Guidelines
- Weather constraints
- Local flying regulations (e.g., FAA)

Takeoff/Landing
- avoid landing under canopy
- with and without the payload
- identify safe landing zone

Record location of traps and where has quad been before
- don't waste battery covering previously covered areas

Separate trips for scouting area and deploying traps

Safety around propellers
- keep propellers safe in spite of hitting something (specification - prop guards)

Detect moving vs still water
- (Specification - drop something in and see what happens)

Override for manual control

Long-flight mode
- coarse vs fine flight mode with sensors

Actions and intentions at waypoints
- mode at different waypoints (dropoff, pickup, find trap, etc)
- what are the available actions at each waypoint
- check for trap at waypoints
- change subsequent actions if quad cannot complete past actions
  - human better at
  - alert human
- prioritize actions (batt low -> fly home immediately)
- manual override for all autonomous actions
