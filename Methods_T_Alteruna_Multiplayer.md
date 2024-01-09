# Multiplayer Methods




## Methods
<table>
<tr>
<td><a href="M_Alteruna_Multiplayer_Connect">Connect</a></td>
<td>Connect to the Alteruna service manually when the config ConnectOnStart is disabled.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_CreateRoom">CreateRoom</a></td>
<td>Create a new room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_DeregisterCodec">DeregisterCodec</a></td>
<td>Deregister a Synchronizable from Alteruna Multiplayer, so that it is no longer being synchronized.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetAllSynchronizables">GetAllSynchronizables()</a></td>
<td>Get a list of all currently registered Synchronizables.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetAllSynchronizables_1">GetAllSynchronizables(List(SynchronizableElement))</a></td>
<td>Get a list of all currently registered Synchronizables.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetAvatar">GetAvatar()</a></td>
<td>Get locally spawned Avatar.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetAvatar_1">GetAvatar(String)</a></td>
<td>Get Avatar by name.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetAvatar_2">GetAvatar(UInt16)</a></td>
<td>Get Avatar by index.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetAvatars">GetAvatars</a></td>
<td>Get all Users from current room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetComponentById_1">GetComponentById(Guid)</a></td>
<td>Get a Unity Component through its UID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetComponentById">GetComponentById(IUniqueID)</a></td>
<td>Get a Unity Component through its UID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetGameObjectById_1">GetGameObjectById(Guid)</a></td>
<td>Get a Unity GameObject through its UID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetGameObjectById">GetGameObjectById(IUniqueID)</a></td>
<td>Get a Unity GameObject through its UniqueID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetLastBlockResponse">GetLastBlockResponse</a></td>
<td>Get reason for connection block.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetObjectById__1_1">GetObjectById(T)(Guid)</a></td>
<td>Get a object inheriting from IAdaptiveSerializableUniqueID through its UID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetObjectById__1">GetObjectById(T)(IUniqueID)</a></td>
<td>Get a object inheriting from IAdaptiveSerializableUniqueID through its UID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetSynchronizable">GetSynchronizable</a></td>
<td>Get a Synchronizable through its UniqueID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUser">GetUser()</a></td>
<td>Get your own User.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUser_1">GetUser(Int32)</a></td>
<td>Get User by index.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUser_2">GetUser(String)</a></td>
<td>Get User by name.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUser_3">GetUser(UInt16)</a></td>
<td>Get User by index.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUsers">GetUsers</a></td>
<td>Get all Users from current room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_InvokeRemoteProcedure">InvokeRemoteProcedure(String, UserId, ProcedureParameters, ISerializable, Reliability, RemoteProcedureReply, RemoteProcedureAck)</a></td>
<td>Invoke a Remote Procedure Call (RPC).</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_InvokeRemoteProcedure_1">InvokeRemoteProcedure(String, UInt16, ProcedureParameters, ISerializable, Reliability, RemoteProcedureReply, RemoteProcedureAck)</a></td>
<td>Invoke a Remote Procedure Call (RPC).</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_IsRegistered_1">IsRegistered(Guid)</a></td>
<td>Check is specified UID registered.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_IsRegistered">IsRegistered(IUniqueID)</a></td>
<td>Check is specified the UniqueID registered.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinFirstAvailable">JoinFirstAvailable</a></td>
<td>Join any available room. Only join rooms that is not full, does not have pin code, and is not invite only.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinMatchmaking">JoinMatchmaking()</a></td>
<td>Join a Room through matchmaking.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinMatchmaking_1">JoinMatchmaking(UInt16)</a></td>
<td>Join a Room through matchmaking using a pin.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinOnDemandRoom">JoinOnDemandRoom()</a></td>
<td>Create and Join a Room. The Room will close when the last player leaves the room. Use <code>CreateRoom</code> for more control.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinOnDemandRoom_1">JoinOnDemandRoom(UInt32)</a></td>
<td>Join Room by id. The Room will close when the last player leaves the room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinRoom">JoinRoom(Room)</a></td>
<td>Join an available Room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_JoinRoom_1">JoinRoom(Room, UInt16)</a></td>
<td>Join an available Room using a pin.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_LoadScene">LoadScene(Int32)</a></td>
<td>Load a scene by index and move Multiplayer object and all Avatars to the new scene.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_LoadScene_1">LoadScene(String)</a></td>
<td>Load a scene by name and move Multiplayer object and all Avatars to the new scene.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_LockRoom">LockRoom</a></td>
<td>Lock current room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_MulticastRemoteProcedure">MulticastRemoteProcedure</a></td>
<td>Invoke a Remote Procedure Call (RPC) for multiple Users.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_RefreshRoomList">RefreshRoomList</a></td>
<td>Refresh the AvailableRooms list containing the currently available Rooms on the server.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_RegisterRemoteProcedure">RegisterRemoteProcedure</a></td>
<td>Register a Remote Procedure.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_RegisterSynchronizable">RegisterSynchronizable</a></td>
<td>Register a Synchronizable to be synchronized through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_ReplyRemoteProcedure">ReplyRemoteProcedure</a></td>
<td>Reply to a Remote Procedure Called by another User.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SendToBucket_3">SendToBucket(Guid, Int32)</a></td>
<td>Synchronize a specific UID to all Users within a specific bucket.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SendToBucket">SendToBucket(CommunicationBridgeUID, Int32, Reliability)</a></td>
<td>Synchronize a specific CommunicationBridgeUID to all Users within a specific bucket.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SendToBucket_1">SendToBucket(IAdaptiveSerializableUniqueID, Int32, Reliability)</a></td>
<td>Synchronize a specific object implementing IAdaptiveSerializableUniqueID to all Users within a specific bucket.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SendToBucket_2">SendToBucket(IUniqueID, Int32, Reliability)</a></td>
<td>Synchronize a specific object implementing IUniqueID to all Users within a specific bucket.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SetRoomName">SetRoomName</a></td>
<td>Rename currently joined room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SetUsername">SetUsername</a></td>
<td>Sets new username if the user is not in a room.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SoftReset">SoftReset</a></td>
<td>Reset some internal fields regrading connection to their default values.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SpawnAvatar">SpawnAvatar()</a></td>
<td>Spawn your avatar.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SpawnAvatar_1">SpawnAvatar(Transform)</a></td>
<td>Spawn Avatar at the position and oration of a transform.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SpawnAvatar_2">SpawnAvatar(Vector3, Quaternion)</a></td>
<td>Spawn Avatar using position and rotation.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_SpawnAvatar_3">SpawnAvatar(Vector3, Vector3)</a></td>
<td>Spawn Avatar using position and rotation.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync">Sync(CommunicationBridgeUID, Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_4">Sync(Guid, Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_2">Sync(IAdaptiveSerializableUniqueID, Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_3">Sync(IUniqueID, Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_1">Sync(CommunicationBridgeUID, List(UInt16), Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_5">Sync(Guid, List(UInt16), Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_TryGetSynchronizable">TryGetSynchronizable</a></td>
<td>Get a Synchronizable through its UniqueID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_UnlockRoom">UnlockRoom</a></td>
<td>Unlock current room.</td></tr>
</table>

## See Also


#### Reference
<a href="T_Alteruna_Multiplayer">Multiplayer Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
