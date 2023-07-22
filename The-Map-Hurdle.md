## The Map
The most complex part of the project and where the project originally stalled.

MVP is a map with a route from the dog's origin to the dog's destination.
A list of volunteers will be plotted along the route, want to only plot volunteers in the area.
The challenge is how to filter volunteers to plot. What do we get back from the map API? What map API to use?

Currently leaning toward TomTom as there's a robust free tier and really good documentation. They're also one of the bigger players so might be easier to sell an application with "TomTom integration" than Mapbox or any of the other APIs.

#### Requirements for a map API: 
- Ability to find route between two points
- Ability to plot points on map
- Point popup for details - just points aren't helpful, need the volunteer's info too

#### Nice to haves: 
- "Add a stop" - calculating the distance from volunteer to route
- "Places" - nice for finding switch off locations and as EVs become more common charging stations

