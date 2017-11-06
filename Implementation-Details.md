# Architecture

The architecture will be open and modular. Contributors will be able to take control remotely and in real-time of the mind of one or more bots by using the web api.

There will be a very crude web visualisation of a world and the bots so anyone can have an overview of the activity. More advanced and fancy visualisations can be contributed later by using the web api.

Main components:
* **World logic**: a simulated time-space continuum filled with objects with physical laws, interraction rules and mechanism, turn based system for bot actions, ...
* **Non-living object** logic (extensible): e.g.  tree, a chair, and how they interract with bots and other objects
* **Living objects**: i.e. bots
* **Web API** for the bots to communicate with the world and its objects
* **Visualisation** (e.g. a 2D map of the world in a web page), via Web API

