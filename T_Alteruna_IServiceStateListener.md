# IServiceStateListener Interface


Service state event listener interface.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public interface IServiceStateListener
```



## Methods
<table>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_GetAllSynchronizables">GetAllSynchronizables</a></td>
<td>Get a list of all currently registered Synchronizables.</td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_GetSynchronizable">GetSynchronizable</a></td>
<td>Get a Synchronizable through its UniqueID.</td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_HasSynchroniable">HasSynchroniable</a></td>
<td>Whether Alteruna Multiplayer currently has a Synchronizable with the specified UniqueID registered.</td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnForceSync">OnForceSync</a></td>
<td>Called before data is synced for a force sync packet.</td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnForceSynced">OnForceSynced</a></td>
<td>Called after data is serialized for a force sync packet.</td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnForceSyncReply">OnForceSyncReply</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnLockAcquired">OnLockAcquired</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnLockDenied">OnLockDenied</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnLockRequested">OnLockRequested</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnPacketRouted">OnPacketRouted</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnPacketSent">OnPacketSent</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnRpcReceived">OnRpcReceived</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_OnUnlocked">OnUnlocked</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_IServiceStateListener_TryGetSynchronizable">TryGetSynchronizable</a></td>
<td>Get a IAdaptiveSerializable through its UniqueID.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
