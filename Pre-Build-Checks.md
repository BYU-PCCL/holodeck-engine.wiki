Before building a binary for use run the following checks:

* Each map is in the project with the appropriate name.
* Each map has a sky sphere, directional light, and sky light.
* The sky sphere references the directional light and the dir light is set to movable
* The correct agent is in each map.
  * The agent has the correct name.
  * The agent has all the correct sensors on it and all the sensors are on.
  * The agent has the appropriate controller.
  * The agent is centered at the origin.
* The correct task is in each map with the correct references.
* The Agent Follower is in the world with the main player controlling it.
* There is no motion blur in the map, or in the project.
* Holodeck is set to on in the HolodeckGameModeBlueprint.
* The viewport is the HolodeckViewportClient.