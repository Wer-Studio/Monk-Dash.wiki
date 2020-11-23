# The player machine state
The game mechanics centers arround a complex machine state of the playable character. The machine state has an input corresponding to the player controlls, a state corresponding to design game states and physics state, and an output corresponding to physics impulses and movements.

## Machine Variables

### Input variables
#### Player Input
- Horizontal Axis: [-1, 1]
- Vertical Axis: [-1, 1]
- Jump Action: {0, 1}
- Dive Action: {0, 1}
- Defense Action: {0, 1}
#### External Forces
- Collisions: [ {Point, Normal, Force....}, .... ] (List of collisions)
### State variables
#### Design States
- Sustainability: {AIRBORNE, GROUNDED, SLIDING}
- Stability: {STABLE, KNOCKED}
- Stance: {OFFENSIVE, DEFENSIVE}
- Formation: {Straight, Diving}
- Monk force: {(x,y)}
- Monk torque: {(a)}
- Arm extension: {(a)}
- Arm rotation: {(a)}
- Arm linear force: {(a)}
- Arm rotation force: {(a)} 

#### Physics States
- Monk Transform: {Position (x,y), Rotation (a) }
- Monk Velocity: {(x,y)}
- Monk Force: {(x,y)}
- Monk Torque: {(a)}
- Polearm Transform: {Position (x,y), Rotation (a) }
- Polearm Velocity: {(x,y)}
- Polearm Force: {(x,y)}
- Polearm Torque: {(a)}

### Output variables
- Monk linear force applied
- Monk torque applied
- Polearm linear force applied
- Polearm rotation force applied


## State machine table
TODO: good luck with that
