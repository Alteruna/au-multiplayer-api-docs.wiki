In this part, we are going to make a simple example in order to understand spawning of players, controller their position and synchronize their transforms. 
All source code is available.

## Setup
Information such as links and license agreements is available on the Alteruna discord server.

Create a new Unity project (Unity 2020.3 or later) and follow the guides [Get Alteruna Multiplayer](https://github.com/Alteruna/au-multiplayer-docs/wiki/00-Get-Alteruna-Multiplayer) and [Activate Your License](https://github.com/Alteruna/au-multiplayer-docs/wiki/01---Activate-Your-License).

1. Add Multiplayer Component
2. Create Player prefabs (Add avatar component, Mark mesh as green if avatar isMe)
3. Add transform synchronizables
4. Add Controller Component, Handle Input (only affect avatar in isMe)
5. Attach to spawn/avatar list in Multiplayer component