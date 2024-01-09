# ServiceState Class


Handle states and events for alternate service.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public class ServiceState
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  ServiceState</td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_Alteruna_ServiceState_GetCodecForId">GetCodecForId</a></td>
<td>Get <code>AdaptiveSerializable</code> for a given codec id.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_InvokeRemoteProcedure">InvokeRemoteProcedure(String, UserId, ProcedureParameters, ISerializable, Reliability, RemoteProcedureReply, RemoteProcedureAck)</a></td>
<td>Invoke a Remote Procedure Call (RPC).</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_InvokeRemoteProcedure_1">InvokeRemoteProcedure(String, UInt16, ProcedureParameters, ISerializable, Reliability, RemoteProcedureReply, RemoteProcedureAck)</a></td>
<td>Invoke a Remote Procedure Call (RPC).</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_MulticastRemoteProcedure">MulticastRemoteProcedure</a></td>
<td>Invoke a Remote Procedure Call (RPC) for multiple Users.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_RegisterRemoteProcedure">RegisterRemoteProcedure</a></td>
<td>Register a Remote Procedure.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_ReplyRemoteProcedure">ReplyRemoteProcedure</a></td>
<td>Reply to a Remote Procedure Called by another User.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_Sync">Sync(SynchronizableElement, Reliability)</a></td>
<td>Serialize and route a package.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_Sync_2">Sync(Guid, IAdaptiveSerializable, Reliability)</a></td>
<td>Serialize and route a package.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_Sync_1">Sync(SynchronizableElement, List(UInt16), Reliability)</a></td>
<td>Serialize and route a package.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_Sync_3">Sync(Guid, IAdaptiveSerializable, List(UInt16), Reliability)</a></td>
<td>Serialize and route a package.</td></tr>
<tr>
<td><a href="M_Alteruna_ServiceState_TryGetCodecForId">TryGetCodecForId</a></td>
<td>Get a <code>AdaptiveSerializable</code> for a given codec id.</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_ServiceState_MAX_LOD">MAX_LOD</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_ServiceState_MIN_LOD">MIN_LOD</a></td>
<td> </td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
