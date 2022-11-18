# Synchronizable Class


Class `Synchronizable` defines a base containing data to be synchronized with other clients in the Room.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.1.0

**C#**
``` C#
public abstract class Synchronizable : CommunicationBridgeUID
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  Synchronizable</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_Alteruna_InterpolationTransformSynchronizable">Alteruna.InterpolationTransformSynchronizable</a><br /><a href="T_Alteruna_Rigidbody2DSynchronizable">Alteruna.Rigidbody2DSynchronizable</a><br /><a href="T_Alteruna_RigidbodySynchronizable">Alteruna.RigidbodySynchronizable</a><br /><a href="T_Alteruna_TransformSynchronizable">Alteruna.TransformSynchronizable</a></td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_Alteruna_Synchronizable_AssembleData">AssembleData</a></td>
<td>Called by the <code>SynchronizableManager</code> after Commit() to collect the data to be synced before sending it.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Commit">Commit</a></td>
<td>This method informs the <code>SynchronizableManager</code> that this synchronizable has new data that needs to be synced.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_DisassembleData">DisassembleData</a></td>
<td>Called by the <code>SynchronizableManager</code> after recieving new data to be synced with this <code>Synchronizable</code>.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_GetMethodAttributeId">GetMethodAttributeId</a></td>
<td>Get id of method with the <code>SynchronizableMethod</code> attribute by name.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_InvokeRemoteMethod">InvokeRemoteMethod(Int32, Object[])</a></td>
<td>Invoke a method with the <code>SynchronizableMethod</code> attribute on all users (exclusive) with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_InvokeRemoteMethod_1">InvokeRemoteMethod(String, Object[])</a></td>
<td>Invoke a method with the <code>SynchronizableMethod</code> attribute on all users (exclusive) with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_OverrideUID">OverrideUID</a></td>
<td>Override this <code>Synchronizables</code> current unique ID with a new Guid.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_ReleaseOwnership">ReleaseOwnership</a></td>
<td>Release ownership of this <code>Synchronizable so that others can take ownership of it.</code></td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Serialize">Serialize</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_SyncUpdate">SyncUpdate</a></td>
<td>Update the internals of the <code>Synchronizable</code>.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_TakeOwnership">TakeOwnership</a></td>
<td>Attempt to take ownership of this <code>Synchronizable</code></td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Unserialize">Unserialize</a></td>
<td> </td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_Synchronizable_BucketBehaviors">BucketBehaviors</a></td>
<td>A list of Bucket Behaviors describing how this Synchronizable is syncrhonized depending on which Bucket it is being sent to.</td></tr>
<tr>
<td><a href="F_Alteruna_Synchronizable_MAX_LOD">MAX_LOD</a></td>
<td>The highest NetLOD value a Synchronizable can have.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
