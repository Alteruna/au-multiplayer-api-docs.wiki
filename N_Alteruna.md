# Alteruna Namespace


Primary namespace for Alteruna Multiplayer



## Classes
<table>
<tr>
<td><a href="T_Alteruna_AttributesSync">AttributesSync</a></td>
<td>Synchronize methods and fields using attributes.</td></tr>
<tr>
<td><a href="T_Alteruna_AttributesSync_SynchronizableField">AttributesSync.SynchronizableField</a></td>
<td>Synchronise target field.</td></tr>
<tr>
<td><a href="T_Alteruna_AttributesSync_SynchronizableMethod">AttributesSync.SynchronizableMethod</a></td>
<td>Synchronise target Method.</td></tr>
<tr>
<td><a href="T_Alteruna_Avatar">Avatar</a></td>
<td><code>Avatar</code> is used to represent a player in a Room.</td></tr>
<tr>
<td><a href="T_Alteruna_Bucket">Bucket</a></td>
<td>Class <code>Bucket</code> is a collection of players used to define NetLOD behaviour.</td></tr>
<tr>
<td><a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a></td>
<td>Holds references and methods for communications with active <code>Multiplayer</code> component. Unlike <code>CommunicationBridgeUID</code>, this component does not have a unique identifier (UID).</td></tr>
<tr>
<td><a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a></td>
<td>Holds references and methods for communications with active <code>Multiplayer</code> and <code>UID</code> components. Can be used to as object reference when sending packages to other clients.</td></tr>
<tr>
<td><a href="T_Alteruna_EnableSynchronizable">EnableSynchronizable</a></td>
<td>A component for synchronizing the enabling or disabling of a GameObject across multiple clients in a multiplayer environment.</td></tr>
<tr>
<td><a href="T_Alteruna_Encryption">Encryption</a></td>
<td>Simple encryption that does not make increase the size of the data transmitted.</td></tr>
<tr>
<td><a href="T_Alteruna_Endpoint">Endpoint</a></td>
<td>Device endpoint.</td></tr>
<tr>
<td><a href="T_Alteruna_InputSynchronizable">InputSynchronizable</a></td>
<td>Synchronize inputs (255 buttons and 255 axis maximum) The input vales will update on this and other clients simultaneously.</td></tr>
<tr>
<td><a href="T_Alteruna_InterpolationTransformSynchronizable">InterpolationTransformSynchronizable</a></td>
<td>Interpolate transform position and rotation using selected interpolation method.</td></tr>
<tr>
<td><a href="T_Alteruna_Multiplayer">Multiplayer</a></td>
<td>The component <code>Multiplayer</code> gives access to all functionality and communication for Alteruna Multiplayer.</td></tr>
<tr>
<td><a href="T_Alteruna_NameGenerator">NameGenerator</a></td>
<td>Class <code>NameGenerator</code> generates names from a random animal and adjective.</td></tr>
<tr>
<td><a href="T_Alteruna_ProcedureParameters">ProcedureParameters</a></td>
<td>Parameters containing data to be sent together with Remote Procedure Calls.</td></tr>
<tr>
<td><a href="T_Alteruna_Reader">Reader</a></td>
<td>Class <code>Writer</code> is used to write data to be sent to other Users through a <code>Synchronizable</code>.</td></tr>
<tr>
<td><a href="T_Alteruna_Rigidbody2DSynchronizable">Rigidbody2DSynchronizable</a></td>
<td><code>Rigidbody2DSynchronizable</code> is a <code>Synchronizable</code> that synchronizes the state of a <code>Rigidbody2D</code> component.</td></tr>
<tr>
<td><a href="T_Alteruna_RigidbodySynchronizable">RigidbodySynchronizable</a></td>
<td>Control and synchronizes an object's position through physics simulation.</td></tr>
<tr>
<td><a href="T_Alteruna_RigidbodySynchronizableCommon">RigidbodySynchronizableCommon</a></td>
<td>Common Rigidbody synchronizable methods and.</td></tr>
<tr>
<td><a href="T_Alteruna_Room">Room</a></td>
<td>The <code>Room</code> class defines a room in the network. Users can join and leave rooms and send data to all other users in the same room.</td></tr>
<tr>
<td><a href="T_Alteruna_Service">Service</a></td>
<td>Alteruna service class.</td></tr>
<tr>
<td><a href="T_Alteruna_ServiceState">ServiceState</a></td>
<td>Handle states and events for alternate service.</td></tr>
<tr>
<td><a href="T_Alteruna_Spawner">Spawner</a></td>
<td>Class <code>Spawner</code> defines a component which can instantiate and destroy objects on all clients in the Room simultaneously.</td></tr>
<tr>
<td><a href="T_Alteruna_SyncedAxis">SyncedAxis</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_SyncedKey">SyncedKey</a></td>
<td>Alternative way of implementing <code>InputSynchronizable</code>.</td></tr>
<tr>
<td><a href="T_Alteruna_Synchronizable">Synchronizable</a></td>
<td>Class <code>Synchronizable</code> defines a base containing data to be synchronized with other clients in the Room. Synchronizable also support attributes, but unlike <code>AttributesSync</code>, it does not auto commit changes in fields marked with the <code>SynchronizableField</code> attribute.</td></tr>
<tr>
<td><a href="T_Alteruna_Synchronizable_SynchronizableField">Synchronizable.SynchronizableField</a></td>
<td>Synchronise target field.</td></tr>
<tr>
<td><a href="T_Alteruna_Synchronizable_SynchronizableMethod">Synchronizable.SynchronizableMethod</a></td>
<td>Synchronise target Method.</td></tr>
<tr>
<td><a href="T_Alteruna_TransformSynchronizable">TransformSynchronizable</a></td>
<td>Class <code>TransformSynchronizable</code> defines a component which synchronizes its game objects transform with other clients in the Playroom.</td></tr>
<tr>
<td><a href="T_Alteruna_TransformSynchronizable2D">TransformSynchronizable2D</a></td>
<td>Class <code>TransformSynchronizable2D</code> defines a component which synchronizes its game objects transform with other clients in the Playroom.</td></tr>
<tr>
<td><a href="T_Alteruna_TransformSynchronizableCommon">TransformSynchronizableCommon</a></td>
<td>Common Transform Synchronizable methods.</td></tr>
<tr>
<td><a href="T_Alteruna_UniqueAvatarChild">UniqueAvatarChild</a></td>
<td>Instantiate a prefab as a child from a array. If avatar index goes beyond the lenght of the array, it will loop.</td></tr>
<tr>
<td><a href="T_Alteruna_UniqueAvatarColor">UniqueAvatarColor</a></td>
<td>Change Hue to a unique color based on avatar index.</td></tr>
<tr>
<td><a href="T_Alteruna_UnityLog">UnityLog</a></td>
<td>Class <code>UnityLog</code> is responsible for logging internal messages and events.</td></tr>
<tr>
<td><a href="T_Alteruna_UnityReader">UnityReader</a></td>
<td>Class <code>UnityReader</code> is used to write Unity types to a <code>Reader</code>.</td></tr>
<tr>
<td><a href="T_Alteruna_UnityWebRequestExtension">UnityWebRequestExtension</a></td>
<td> </td></tr>
<tr>
<td><a href="T_Alteruna_UnityWriter">UnityWriter</a></td>
<td>Class <code>UnityWriter</code> is used to write Unity types to a <code>Writer</code>.</td></tr>
<tr>
<td><a href="T_Alteruna_User">User</a></td>
<td>User class containing index and name.</td></tr>
<tr>
<td><a href="T_Alteruna_UtcTime">UtcTime</a></td>
<td>Useful time related fields using global time. Note that its its common for the system time to be inaccurate, expect a difference by 5 seconds. If the machine time is not automatically updated, it can be up to much more.</td></tr>
<tr>
<td><a href="T_Alteruna_VoiceSynchronizable">VoiceSynchronizable</a></td>
<td>Synchronizable component for voice chat.</td></tr>
<tr>
<td><a href="T_Alteruna_Writer">Writer</a></td>
<td>Class <code>Reader</code> is used to read data recieved from another User.</td></tr>
</table>

## Structures
<table>
<tr>
<td><a href="T_Alteruna_BucketBehavior">BucketBehavior</a></td>
<td>Behavior of a LOD bucket.</td></tr>
</table>

## Interfaces
<table>
<tr>
<td><a href="T_Alteruna_IAdaptiveSerializableUniqueID">IAdaptiveSerializableUniqueID</a></td>
<td>Combines the IAdaptiveSerializable and the IUniqueID interface.</td></tr>
<tr>
<td><a href="T_Alteruna_IInput">IInput</a></td>
<td>Alteruna Input interface. Can be used to create a custom synced input system.</td></tr>
<tr>
<td><a href="T_Alteruna_IServiceListener">IServiceListener</a></td>
<td>Service event listener interface.</td></tr>
<tr>
<td><a href="T_Alteruna_IServiceStateListener">IServiceStateListener</a></td>
<td>Service state event listener interface.</td></tr>
<tr>
<td><a href="T_Alteruna_IUniqueID">IUniqueID</a></td>
<td>Class <code>UniqueID</code> defines an application-wide unique ID for identifying objects deciding where to rout data in a Room.</td></tr>
</table>

## Delegates
<table>
<tr>
<td><a href="T_Alteruna_RemoteProcedure">RemoteProcedure</a></td>
<td>RPC delegate.</td></tr>
<tr>
<td><a href="T_Alteruna_RemoteProcedureAck">RemoteProcedureAck</a></td>
<td>RPC ack delegate.</td></tr>
<tr>
<td><a href="T_Alteruna_RemoteProcedureReply">RemoteProcedureReply</a></td>
<td>RPC reply delegate.</td></tr>
</table>

## Enumerations
<table>
<tr>
<td><a href="T_Alteruna_AttributesSync_LocalBehavior">AttributesSync.LocalBehavior</a></td>
<td>Behaviour of local invocation of remote methods.</td></tr>
<tr>
<td><a href="T_Alteruna_AvatarBehavior">AvatarBehavior</a></td>
<td>Behavior for avatar spawning.</td></tr>
<tr>
<td><a href="T_Alteruna_InterpolationTransformSynchronizable_InterpolationMethodType">InterpolationTransformSynchronizable.InterpolationMethodType</a></td>
<td>Methods for interpolate, extrapolate, and other.</td></tr>
<tr>
<td><a href="T_Alteruna_InterpolationTransformSynchronizable_LocalBehaviourType">InterpolationTransformSynchronizable.LocalBehaviourType</a></td>
<td>Behavior of how to polate transform locally.</td></tr>
<tr>
<td><a href="T_Alteruna_SyncedKey_KeyMode">SyncedKey.KeyMode</a></td>
<td>Key behavior mode</td></tr>
<tr>
<td><a href="T_Alteruna_TransformSynchronizableCommon_Transform2DAxes">TransformSynchronizableCommon.Transform2DAxes</a></td>
<td>Flags for setting what axis to sync.</td></tr>
<tr>
<td><a href="T_Alteruna_TransformSynchronizableCommon_TransformSyncConstraint">TransformSynchronizableCommon.TransformSyncConstraint</a></td>
<td>Flags for setting what axis to sync.</td></tr>
<tr>
<td><a href="T_Alteruna_UserId">UserId</a></td>
<td>User Indexes to target multiple users.</td></tr>
<tr>
<td><a href="T_Alteruna_VoiceSynchronizable_BitDepth">VoiceSynchronizable.BitDepth</a></td>
<td>Bit depth for audio quality.</td></tr>
<tr>
<td><a href="T_Alteruna_VoiceSynchronizable_EncryptionType">VoiceSynchronizable.EncryptionType</a></td>
<td>Encoding types for data compression.</td></tr>
</table>