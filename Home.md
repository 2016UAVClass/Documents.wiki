# Requirements

Pick up trap
- regardless of orientation
- confirmation of trap retrieval
- fiduciary markers to facilitate
- hook on trap

Release trap

Carry trap safely
- fly with and without payload
- device to hold trap

Subdivide area into zones to place traps
- find safe landing spots (ML to determine what is safe)
- good trap locations, where are the mosquitos
- decision support for trap location selection
  - with learning to autonomously select locations
  - where do the mosquitos live
- communication to efficiently cover the area

Locate trap precisely
- localization

Determine range of the quadrotor
- with and without trap

Ground control station
- set waypoints
- pathfinding for safe flight through obstacles (SLAM)

Failsafe for inevitable software failure

Security for trap/quad system
- system for localization (in case of failure)

REALLY SICK FLAME DETAILING

Environmental hardening

Takeoff/Landing
- avoid landing under canopy

Avoid other vehicles in the air

Automatic return to home in error cases
- out of range for battery level
- loss of control
- parachute for safe landing in extreme failure
  - rapid drop

Safe flight
- wind
- weather
- with and without trap
  - how does trap pickup affect flight characteristics
- fine sensing for smaller but deadly obstacles
- actually avoid the obstacle
- avoid certain areas based on observations

System monitoring for status
- continuous logging/black box
- streaming selected data back to ground station

Legal flying
- programmable no fly zones

Environment map/satellite to determine how to reach locations

Record location of traps and where has quad been before
- don't waste battery covering previously covered areas

Separate trips for scouting area and deploying traps

Safety around propellors
- keep propellors safe in spite of hitting something (prop guards)

Detect moving vs still water
- drop something in and see what happens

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

Quad/trap communication
- active sensing
- bluetooth
  - scheduled communication for battery efficiency
- communication independent of quad orientation