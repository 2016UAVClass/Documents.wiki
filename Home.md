TEAMS

Planning/Simulation
- Multi-vehicle coordination (System Mission 1)
- strategic deployment (System Mission 2)
- Vehicle Challenges

Platform 
- Navigation - managing waypoints, avoid nofly zones
- mission supervision/diagnostics - GCS, handoffs etc.
- flight stability - how to fly, tune controllers, modeling 

Payload
- Trap localization and descent control 
- Manipulator and trap hardware

planning/software team
Platform how to fly and stay in the air - hardware
Payload operating payload

# Requirements

Pick up trap and carry trap safely
- confirmation of trap retrieval
- device to hold trap
- UAV attach self to trap (specification - hook on trap)

Locate trap precisely
- localization
- Communication between trap and UAV that is independent of vehicle orientation
- (Specification - active sensing, bluetooth - scheduled communication for battery efficiency)
 - (specification - fiduciary markers to facilitate)

Release trap
- ensure trap is upright

Fly 
- with and without payload
- Determine UAV's range with and without payload
- Avoid other vehicles/obstacles in the air

Subdivide area into zones to place traps
- find safe landing spots (Specification - ML to determine what is safe)
- good trap locations
- decision support for trap location selection
  - (Specification - with learning to autonomously select locations)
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

Automatic return to home in error cases
- out of range for battery level
- loss of control
- loss of communication

Security for trap/quad system (Keep people from messing with it)
- system for locating the UAV when it crashes (in case of failure)

(Specification - REALLY SICK FLAME DETAILING)

Environmental hardening
- Different levels of ambient light (may get transferred sensors)
- Wind gusts

Perform Safe flight - Sensors
- wind
- Trap should not impede sensor and hardware performance
- with and without trap
  - how does trap pickup affect flight characteristics
- actually avoid the obstacle, aka No fly zones
- Process provided map and plan paths
- Program no fly zones

Deployment Guidelines
- Weather constraints
- Local flying regulations (e.g., FAA)

Takeoff/Landing
- with and without the payload
- identify safe landing zone

Record where has quad been before
- don't waste battery covering previously covered areas

Safety around propellers
- keep propellers safe in spite of hitting something (specification - prop guards)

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

REQUIREMENTS NOT NEEDED
Subdivide area into zones to place traps
   - Trap location specification - where do the mosquitos live 

Pickup trap
- regardless of orientation

Perform Safe flight - Sensors
- weather
- fine sensing for smaller but deadly obstacles
- avoid certain areas based on a priori observations
- Environment map/satellite to determine how to reach locations

Environmental Hardening
- Fly in the rain/water (light rain)
- Trees and branches - hanging obstructions

Failsafe for inevitable software failure
- Method to avoid vehicle loss from rapid vehicle drop (Specification - parachute for safe landing in extreme failure)
  - rapid drop

Detect moving vs still water
- (Specification - drop something in and see what happens)

Takeoff/Landing
- avoid landing under canopy

Record location of traps and where has quad been before
- don't waste battery covering previously covered areas

Separate trips for scouting area and deploying traps