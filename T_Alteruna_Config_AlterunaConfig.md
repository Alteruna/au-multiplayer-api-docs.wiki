# AlterunaConfig Class


Configuration for Alteruna. The settings are accessed from the project settings under Alteruna Multiplayer.



## Definition
**Namespace:** <a href="N_Alteruna_Config">Alteruna.Config</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.1

**C#**
``` C#
public class AlterunaConfig : ScriptableObject
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  ScriptableObject  →  AlterunaConfig</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_Alteruna_Config_AlterunaConfig__ctor">AlterunaConfig</a></td>
<td> </td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Alteruna_Config_AlterunaConfig_AllowMultiplayerSingleton">AllowMultiplayerSingleton</a></td>
<td>Allow the usage of singleton for location the multiplayer reference.</td></tr>
<tr>
<td><a href="P_Alteruna_Config_AlterunaConfig_ConnectOnStart">ConnectOnStart</a></td>
<td>Automatically connect to alteruna services on start.</td></tr>
<tr>
<td><a href="P_Alteruna_Config_AlterunaConfig_DisableCamerasOnNonOwnedAvatars">DisableCamerasOnNonOwnedAvatars</a></td>
<td>When true, cameras will be automatically disabled on avatars that are not owned by the local client.</td></tr>
<tr>
<td><a href="P_Alteruna_Config_AlterunaConfig_EnableLOD">EnableLOD</a></td>
<td>Enable the network level of detail system.</td></tr>
<tr>
<td><a href="P_Alteruna_Config_AlterunaConfig_SimpleAttributes">SimpleAttributes</a></td>
<td>Simple attributes changed the method of invoking attributes for all clients. Simply calling the method will resolve in the attribute being invoked on all clients (inclusive).</td></tr>
<tr>
<td><a href="P_Alteruna_Config_AlterunaConfig_Transport">Transport</a></td>
<td>Target network transportation layer to utilize. WebSocket only works in WebGL builds. TCP is compatible with WebSocket.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna_Config">Alteruna.Config Namespace</a>  
