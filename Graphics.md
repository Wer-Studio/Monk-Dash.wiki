## Procedural animation.
#### Animation States.
This are the animations that we want to support:
* [HM] Horitzontal movement, depends on the velocity. This animation state accounts for both running and walking.
* [ID] Idle.
* [CR] Crouch movement. The player can horitzontally move while crouched. This state will be used as the spring for the jump landing.
* [JI] Jump impulsing. Vertical movement with positive velocity.
* [FA] Falling. Vertical movement with negative velocity. Free fall state.
 
#### RIG.
Body:
  * Torso.
    * Head.    
    * Arm.
      * Forearm.
        * Hand.
    * Leg.
      * Tibia.
        * Foot.

#### Key frames.
* [HM] 8 frames (the character isn't symmetric from the camera POV). 2 frames running 2 frames walking for each front foot (2) = 8.
* [ID] 2 frames (or 1 frame and extrapolate).
* [CR] 5 frames. 2 frames to crouch for each front foot + 1 frame crouch idle = 5.
* [JI] 1 frame. 
* [FA] 1.