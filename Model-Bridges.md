<img src="https://github.com/SamGomes/GIMME/wiki/Images/PlayerModelBridge.png" width="300">
<img src="https://github.com/SamGomes/GIMME/wiki/Images/TaskModelBridge.png" width="300">

The model bridges allow more flexible use of GIMME. As the names suggest, they implement the Bridge pattern, where the functionalities between two modules are decoupled. 
The model bridges are responsible for connecting data structures like databases with internal processes. Two abstract data bridges are currently implemented: the PlayerModelBridge and TaskModelBridge. In order to develop custom database connections, the user only has to create a child class of each of these functions. Thus, the access procedures are controlled by the programmer, but the access patterns can be left unchanged.