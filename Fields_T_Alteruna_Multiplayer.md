# Multiplayer Fields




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
<td>Event invoked after successfully connecting to a server.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnDisconnected">OnDisconnected</a></td>
<td>Event invoked after disconnecting from a server.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnForceSync">OnForceSync</a></td>
<td>Called before data is synced for a force sync packet.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnForceSynced">OnForceSynced</a></td>
<td>On client request a force sync package.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnForceSyncReply">OnForceSyncReply</a></td>
<td>Invoked when received force sync data from other player.</td></tr>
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
<td>Send packet event.</td></tr>
<tr>
<td><a href="F_Alteruna_Multiplayer_OnRoomJoined">OnRoomJoined</a></td>
<td>Event invoked after successfully joining a Room.</td></tr>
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
<a href="T_Alteruna_Multiplayer">Multiplayer Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
