# atc-sim

_atc-sim is a real-time air traffic control simulation game inspired by [Mini Airways](https://store.steampowered.com/app/2289650/Mini_Airways_ATC_simulator/)._

Players take on the role of air traffic control, responsible for managing airport runway operations and vectoring aircraft to their destinations via drag-and-drop mouse events - all the while keeping them within the airspace bounds, avoiding mid-air collisions, and preventing the queue of backlogged departing planes from overflowing.

example round (7x speed):

https://github.com/user-attachments/assets/e1e90686-01aa-4c56-8058-cb40998ddb6f

## Gameplay Overview

- **Arrivals and Departures:** Manage both arriving and departing planes at once, using a shared runway that can be approached from either end
- **Drag-to-command controls:** Set aircraft headings and command landings/takeoffs via drag-and-drop mouse events, with visual indicators informing the validity of runway/waypoint approaches
- **Autonomous Aircraft Navigation:** Aircraft autonomously navigate to waypoints/runways once valid flight paths are set 
- **Colour-coded Waypoints:** Navigate each departing aircraft to its corresponding waypoint
- **Takeoff Queue/Backlog:** Departing aircraft spawn in the takeoff queue, which will overflow and trigger game over if left unattended for too long
- **Progressive Difficulty Scaling:** Arriving and departing aircraft spawn more frequently as the game progresses

## Technical Design

### Flight Path Validation & Autonomous Navigation

#### Departing Aircraft

#### Arriving Aircraft

### Simulation Engine

### Code Structure

### Class Diagram

