# SynchronizableCommon.RigidbodySynchronizableCommon Class


Common Rigidbody synchronizable methods and.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.0

**C#**
``` C#
public class RigidbodySynchronizableCommon : Synchronizable
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  <a href="T_Alteruna_Synchronizable">Synchronizable</a>  →  SynchronizableCommon.RigidbodySynchronizableCommon</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_Alteruna_Rigidbody2DSynchronizable">Alteruna.Rigidbody2DSynchronizable</a><br /><a href="T_Alteruna_RigidbodySynchronizable">Alteruna.RigidbodySynchronizable</a></td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon__ctor">SynchronizableCommon.RigidbodySynchronizableCommon</a></td>
<td> </td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_AssembleData">AssembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_AssembleData">Synchronizable.AssembleData(Writer, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_Awake">Awake</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_DisassembleData">DisassembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_DisassembleData">Synchronizable.DisassembleData(Reader, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_FixedUpdate">FixedUpdate</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_IsSleeping">IsSleeping</a></td>
<td>Is the rigidbody sleeping?</td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_OnCollisionEnter">OnCollisionEnter</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_OnCollisionEnter2D">OnCollisionEnter2D</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_Possessed">Possessed</a></td>
<td><br />(Overrides <a href="M_Alteruna_CommunicationBridge_Possessed">CommunicationBridge.Possessed(Boolean, User)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_Serialize">Serialize</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_Serialize">Synchronizable.Serialize(ITransportStreamWriter, Byte, Boolean)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_Sleep">Sleep</a></td>
<td>Forces a rigidbody to sleep at least one frame.</td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_SyncSettings">SyncSettings</a></td>
<td>Syncs settings to all clients. Required for changing settings during runtime.</td></tr>
<tr>
<td><a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_WakeUp">WakeUp</a></td>
<td>Forces a rigidbody to wake up.</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_AllowCollisionToAssumeOwner">AllowCollisionToAssumeOwner</a></td>
<td>When false, collisions will not cause the object to switch which client is simulated on.</td></tr>
<tr>
<td><a href="F_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_FullSyncEveryNSync">FullSyncEveryNSync</a></td>
<td>sync velocity and position every Nth sync.</td></tr>
<tr>
<td><a href="F_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_IgnoredLayers">IgnoredLayers</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_SendData">SendData</a></td>
<td>Only one client can control the object at a time. Enabling this will disable it on all other clients.</td></tr>
<tr>
<td><a href="F_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_SyncEveryNUpdates">SyncEveryNUpdates</a></td>
<td>How often to automatically sync data in skips of FixedUpdate.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
[!:https://docs.unity3d.com/ScriptReference/Rigidbody.html]  
