In this part, we are going to make a simple example in order to understand spawning of players, controller their position and synchronize their transforms. 
All source code is available.

## Setup
Information such as links and license agreements is available on the Alteruna discord server.

Create a new 2D project in Unity (Unity 2020.3 or later) and follow the guides [Get Alteruna Multiplayer](https://github.com/Alteruna/au-multiplayer-docs/wiki/00-Get-Alteruna-Multiplayer) and [Activate Your License](https://github.com/Alteruna/au-multiplayer-docs/wiki/01---Activate-Your-License).

1. Add Multiplayer Component
2. Create Player object 
3. Add cube mesh 
4. Add avatar component
5. Add transform synchronizables
6. Create AvatarController script, Handle Input (only affect avatar in isMe) and decorate cube (green if isMe)
7. Save as prefab
9. Attach to spawn/avatar list in Multiplayer component