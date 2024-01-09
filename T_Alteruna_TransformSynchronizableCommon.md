# TransformSynchronizableCommon Class


Common Transform Synchronizable methods.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public abstract class TransformSynchronizableCommon : Synchronizable
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  <a href="T_Alteruna_Synchronizable">Synchronizable</a>  →  TransformSynchronizableCommon</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_Alteruna_TransformSynchronizable">Alteruna.TransformSynchronizable</a><br /><a href="T_Alteruna_TransformSynchronizable2D">Alteruna.TransformSynchronizable2D</a></td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon__ctor">TransformSynchronizableCommon</a></td>
<td> </td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Alteruna_TransformSynchronizableCommon_RefreshRate">RefreshRate</a></td>
<td>Set How often to automatically sync data. Can be set between once every hour and 120 times per second.</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_AssembleData">AssembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_AssembleData">Synchronizable.AssembleData(Writer, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_Awake">Awake</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_CanSync">CanSync</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_DisassembleData">DisassembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_DisassembleData">Synchronizable.DisassembleData(Reader, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_OnValidate">OnValidate</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_Possessed">Possessed</a></td>
<td><br />(Overrides <a href="M_Alteruna_CommunicationBridge_Possessed">CommunicationBridge.Possessed(Boolean, User)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_Reset">Reset</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_Reset">Synchronizable.Reset()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_Serialize">Serialize</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_Serialize">Synchronizable.Serialize(ITransportStreamWriter, Byte, Boolean)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_Teleport">Teleport(Vector2)</a></td>
<td>Set position of transform and sync it to all clients.</td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_Teleport_1">Teleport(Vector3)</a></td>
<td>Set position of transform and sync it to all clients.</td></tr>
<tr>
<td><a href="M_Alteruna_TransformSynchronizableCommon_Unpossessed">Unpossessed</a></td>
<td><br />(Overrides <a href="M_Alteruna_CommunicationBridge_Unpossessed">CommunicationBridge.Unpossessed()</a>)</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_TransformSynchronizableCommon_UseGlobalPosition">UseGlobalPosition</a></td>
<td>Sync global position and rotation, otherwise use local.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
