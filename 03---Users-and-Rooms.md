## What is a User? ##
Each running instance of an application will be assigned a generated user name and a unique UD when the Multiplayer component is created. This name is what identifies the user on the network.
You can see your assigned user name in the inspector window for the Multiplayer component in Play mode. (Figure 2.1)

![image](https://user-images.githubusercontent.com/62545992/172618611-a21dfd32-d885-482a-a066-dcd0fabb898e.png)<br><sub>Figure 2.1</sub>

## What is a Room? ##
A room is a session that users can join to sync data and application state between each other. Rooms can be found and joined through the Room Finder Tool (see Alteruna Multiplayer Development Environment). Rooms can be hosted either by a user on a LAN, or on a hosted cloud server.

A room on a LAN is a session of at least one joined user. You can either join other rooms by identifying them on the network using the Room Finder Tool or create and start one of your own. When you create your own room, Alteruna Multiplayer will publish your availability to other users on the local network.




