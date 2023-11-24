# Multiplayer Class


The component `Multiplayer` gives access to all functionality and communication for Alteruna Multiplayer.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.1

**C#**
``` C#
public class Multiplayer : MonoBehaviour
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  Multiplayer</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_Alteruna_Multiplayer_AvailableRooms">AvailableRooms</a></td>
<td>A list of all the currently available Rooms on the server.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_Connected">Connected</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_CurrentRoom">CurrentRoom</a></td>
<td>The Room we are currently connected to.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_Disconnected">Disconnected</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_ForceSynced">ForceSynced</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_InRoom">InRoom</a></td>
<td>Whether currently connected to a Room.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_Instance">Instance</a></td>
<td>Static singleton instance of the <code>Multiplayer</code> component. Note that this feature may not work as intended when used in combination with the multi-client tool.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_IsConnected">IsConnected</a></td>
<td>Whether currently connected to a server.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_JoinRejected">JoinRejected</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_LockAcquired">LockAcquired</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_LockDenied">LockDenied</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_LockRequested">LockRequested</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_LockUnlocked">LockUnlocked</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_LowestUserIndex">LowestUserIndex</a></td>
<td>The index of the user with the lowest index. Updates after the other joined and room joined events.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_MaxPlayers">MaxPlayers</a></td>
<td>The global maximum amount of players allowed in a single Room. Rooms can be created with a lower player limit, but not higher.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_Me">Me</a></td>
<td>The User representing the local player.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_NetworkError">NetworkError</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_NetworkStatistics">NetworkStatistics</a></td>
<td>Statistic on network data send and received in Kilobytes unless defined.</td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_OtherUserJoined">OtherUserJoined</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_OtherUserLeft">OtherUserLeft</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_PacketReceived">PacketReceived</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_PacketSent">PacketSent</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_RoomJoined">RoomJoined</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_RoomLeft">RoomLeft</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="P_Alteruna_Multiplayer_RoomListUpdated">RoomListUpdated</a></td>
<td><strong>Obsolete.</strong></td></tr>
</table>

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
<td><a href="M_Alteruna_Multiplayer_GetGameObjectById_1">GetGameObjectById(Guid)</a></td>
<td>Get a Unity GameObject through its UID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetGameObjectById">GetGameObjectById(IUniqueID)</a></td>
<td>Get a Unity GameObject through its UniqueID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetLastBlockResponse">GetLastBlockResponse</a></td>
<td>Get reason for connection block.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetSynchronizable">GetSynchronizable</a></td>
<td>Get a Synchronizable through its UniqueID.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUser">GetUser()</a></td>
<td>Get your own User.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_GetUser_1">GetUser(Int32)</a></td>
<td> </td></tr>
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
<td><a href="M_Alteruna_Multiplayer_HasSynchroniable">HasSynchroniable</a></td>
<td>Whether Alteruna Multiplayer currently has a Synchronizable with the specified UniqueID registered.<br /><strong>Obsolete.</strong></td></tr>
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
<td><a href="M_Alteruna_Multiplayer_Sync_3">Sync(Guid, Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_1">Sync(IAdaptiveSerializableUniqueID, Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_2">Sync(IUniqueID, Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_Sync_4">Sync(Guid, List(UInt16), Reliability)</a></td>
<td>Synchronize a specific Synchronizable through Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="M_Alteruna_Multiplayer_UnlockRoom">UnlockRoom</a></td>
<td>Unlock current room.</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_Multiplayer_AvatarPrefab">AvatarPrefab</a></td>
<td>The prefab to spawn as an Avatar if SpawnAvatarOnJoin is true.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_AvatarSpawning">AvatarSpawning</a></td>
<td>Avatar spawning behavior.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_AvatarSpawnLocation">AvatarSpawnLocation</a></td>
<td>The location at which to spawn Avatars.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_AvatarSpawnLocations">AvatarSpawnLocations</a></td>
<td>An indexed list of the locations at which to spawn Avatars.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_Buckets">Buckets</a></td>
<td>A list containing all of the existing Buckets in the application.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_LogLevel">LogLevel</a></td>
<td>The lowest level of logs to print to the console.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_NetworkPrefs">NetworkPrefs</a></td>
<td>Similar to Unity's PlayerPrefs, but stores data in the cloud. It is recommended to use its asynchronous methods.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnConnected">OnConnected</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnDisconnected">OnDisconnected</a></td>
<td>Event invoked after disconnecting from a server.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnForceSynced">OnForceSynced</a></td>
<td>On client request a force sync package.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnJoinRejected">OnJoinRejected</a></td>
<td>Event invoked on join event rejected with a rejection reason.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnLockAcquired">OnLockAcquired</a></td>
<td>Event invoked when successfully receives ownership for any object.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnLockDenied">OnLockDenied</a></td>
<td>Event invoked when an attempt to gain ownership over a object is denied.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnLockRequested">OnLockRequested</a></td>
<td>Event invoked on ownership requests.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnLockUnlocked">OnLockUnlocked</a></td>
<td>Event invoked when a object releases its ownership.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnNetworkError">OnNetworkError</a></td>
<td>Event invoked if any network related errors occur.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnOtherUserJoined">OnOtherUserJoined</a></td>
<td>Event invoked when other User joined the Room. When joining a room, this event will be invoked for every User already in the Room.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnOtherUserLeft">OnOtherUserLeft</a></td>
<td>Event invoked after another User left the Room.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnPacketReceived">OnPacketReceived</a></td>
<td>Receive packet event.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnPacketSent">OnPacketSent</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnRoomJoined">OnRoomJoined</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnRoomLeft">OnRoomLeft</a></td>
<td>Event invoked on successfully leaving a room.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnRoomListUpdated">OnRoomListUpdated</a></td>
<td>Event invoked when the AvailableRooms list is modified.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnRpcReceived">OnRpcReceived</a></td>
<td>On remote procedure call received. Multiplayer, name, sender</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnRpcRegistered">OnRpcRegistered</a></td>
<td>On remote procedure call registered.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnRpcSent">OnRpcSent</a></td>
<td>On remote procedure call sent. Multiplayer, name, target, isMulticast</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_SpawnAvatarPerIndex">SpawnAvatarPerIndex</a></td>
<td>Weather Avatars should be spawned in different locations based on their index in the Room.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
