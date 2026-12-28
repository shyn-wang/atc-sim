# atc-sim

_atc-sim is a real-time air traffic control simulation game inspired by [Mini Airways](https://store.steampowered.com/app/2289650/Mini_Airways_ATC_simulator/)._

Players take on the role of air traffic control, responsible for managing airport runway operations and vectoring aircraft to their destinations via drag-and-drop mouse events - all the while keeping them within the airspace bounds, avoiding mid-air collisions, and preventing the queue of backlogged departing planes from overflowing.

example round (7x speed):

https://github.com/user-attachments/assets/6cc13b24-95f6-407e-97f9-24afd43a4a0c

## Gameplay Overview

- **Arrivals and Departures:** Manage both arriving and departing planes at once, using a shared runway that can be approached from either end
    - **Arriving Aircraft:** Navigate each arriving aircraft to the runway
    - **Departing Aircraft:** Navigate each departing aircraft to its corresponding (randomly spawned) colour-coded waypoint & prevent the takeoff queue from overflowing
- **Drag-and-drop controls:** Set aircraft headings and command landings/takeoffs via drag-and-drop mouse events, with visual indicators informing the validity of runway/waypoint approaches
- **Autonomous Aircraft Navigation:** Aircraft autonomously navigate to waypoints/runways once valid flight paths are set 
- **Progressive Difficulty Scaling:** Arriving and departing aircraft spawn more frequently as the game progresses

## Technical Design

### Flight Path Validation & Autonomous Navigation

#### Departing Aircraft

When a player attempts to vector a departing aircraft to its corresponding waypoint, the game provides visual feedback on the validity its flight path by calculating if the plane can reach the waypoint within a single turn _(followed by fixed-heading flight)_. 

`Waypoint.isReachable()` computes the aircraft's turning circle _(circle traced by the plane turning at its max rate)_ on the side it would turn to achieve the waypoint heading in the least time, then evaluates to true or false subject to the waypoint's position relative to the circle
1. The waypoint is **inside** of the turning circle: the waypoint **cannot** be reached in a single turn **>>** flight path is invalid (**red**)
2. The waypoint is **outside** of the turning circle: the waypoint **can** be reached in a single turn **>>** flight path is valid (**green**)

#### Arriving Aircraft

When a player attempts to vector an arriving aircraft to either of the two runways, the game checks if the approach is valid given the plane's current position and heading relative to the runway.

The check is performed against a point 70 px ahead of the runway start - both the plane's bearing to that point and its heading must be within set error tolerances, with strictness depending on distance from the runway. This ensures that any landing aircraft has sufficient distance to make up its bearing & heading error such that it arrives at the 70 px point both on the runway centreline and facing runway heading.
 
| Distance | Max bearing error | Max heading error |
|---|---|---|
| Under 150 px | 8° | 15° |
| 150–250 px | 14° | 30° |
| 250–350 px | 20° | 45° |
| 350–500 px | 40° | 70° |
| 500–600 px | 55° | 85° |
| 600 px and over | 65° | 100° |

<figure>
  <img width="1920" height="1080" alt="approach_cones-2" src="https://github.com/user-attachments/assets/b8619ad5-d214-4240-93b1-1fe7d4949001" />
  <figcaption><em>Visualization of the approach cones (max bearing error) for each runway. An aircraft is on a valid approach if it is in one of the shaded segments with a heading deviation within the tolerated range.</em></figcaption>
</figure>

<br>
<br>

Once an aircraft is confirmed to be on a valid approach, it will autonomously approach and land by tracing a tractrix-based curve following a carrot-on-a-stick guidance algorithm.

Landing planes continuously target a moving point on the extended runway centreline located 90 px ahead of the aircraft's own position along it, producing a smooth, curved intercept trajectory. At the 70 px marker, the aircraft then snaps onto the runway heading (essentially invisible to the player) and executes the landing. 

### Simulation Engine

#### Game Loop

`Main` runs a JavaFX `AnimationTimer` that calls `Game.manageAllPlanes()` once per frame. Each frame:
 
1. Advances the spawn timer and spawns an aircraft if it is due
2. Updates the position of every active aircraft & checks whether the runway is occupied
3. Checks for aircraft leaving the airspace & for collisions
4. Updates takeoff queue backlog countdowns
5. Deletes landed or delivered planes & adds to the score
 
All timing and speeds are counted in frames at 60 FPS

#### State Management

Aircraft state is stored as a string and drives each subclass' behaviour
 
| Plane | Sequence |
|---|---|
| Arrival | `airborne` → `targeting runway` → `final approach` → `landing` → `landed` |
| Departure | `ground` → `dragging from takeoff queue` → `taking off` → `climb` → `airborne` → `locked on waypoint` → `targeting waypoint` → `reached waypoint` |


### Code Structure

| Class | Role |
|---|---|
| `Main` | Menus, screen switching, game loop |
| `Game` | Aircraft/Waypoint spawning, player input, scoring, game-over checks |
| `Plane` | Shared movement behaviour |
| `ArrivingPlane` | Approach & landing |
| `DepartingPlane` | Takeoff & waypoint navigation |
| `Runway` | Runway position & approach validation |
| `Waypoint` | Departure destinations |
| `Util` | Shared helpers & score saving |

### Class Diagram

<img width="4242" height="9596" alt="atc_uml_fixed" src="https://github.com/user-attachments/assets/6098ddd1-327c-4818-aa0a-b11effd2ef6d"/>

