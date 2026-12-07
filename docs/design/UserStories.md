# User Stories and Rules: to guide TDD

> [!CAUTION]
> This is to be improved!

## User Stories

It follows the classical schema of a user story:
```
As a [user], I want [Goal], so that (I can) [Reason].
```
> [!NOTE]
> The only user is the Network Operator

| Goal | Reason |
| --- | --- |
| Add a city | Welcome railway stations. |
| Remove a city | Simplify the network.|
| Add a Railway station in a city | Welcome trains. |
| Remove (Delete) a Railway Station | Simplify the network if there are too many stations in one restricted area.|
| Add a track in a railway station | More trains can be welcomed.|
| Remove a track in a railway station | Simplify the station if a track is useless.|
| Declare a track free | Trains can enter the railway station on that track.|
| Declare a track occupied | Trains must enter on another track.|
| Add a rail line | Trains can circulate on it, linking two stations.|
| Remove a rail line | Simplify the network if it is useless.|
| Divide a rail line | Add a railway station in between.|
| Merge a rail line | Keep the network stable and coherent if a railway station is removed in between.|
| Create a regular trip (with trajectory and departure/arrival date and time) | It has a fixed trajectory and departure/arrival time.|
| Remove a regular trip | Simplify the management of the network if this regular trip is useless.|
| Add a train | Perform trips.|
| Remove a train | Simplify the management of the network if it is useless.|
| Add a wagon to a train | Increase the seat capacity of the trains.|
| Remove a wagon from a train | Decrease the seat capacity of the trains.|
| Declare a train available for a trip | This train can be used for the specific trip.|
| Declare a train unavailable for a trip | Another train must be used for this specific trip.|
| Assign a train to a regular trip | The same train is used for a specific trip. |
| Unassign a train from a regular trip | The train can be assigned to another trip.|
| Add a trip to the timetable | The trip is programmed. |
| Remove a trip from the timetable | The trip is no more programmed. |

## Rules
- A day in the simulation must not correspond to more than an actual day. It can be some hours for example.
- The removal of a station must take place only when all the ongoing trips that go from, to, or across that station are finished. The station to remove is placed in a decommissionning state, that stops new trips from using it, and let current trips finish.
- The removal of a train implies the removal of a trip it is assigned to if it is the case and if there is no other train to replace it.
- A trip has a trajectory and a departure and arrival time. A regular trip is a trip that repeats on a regular basis in time.