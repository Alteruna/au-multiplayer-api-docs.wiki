# Avatar Class


`Avatar` is used to represent a player in a Room.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.1.5

**C#**
``` C#
public class Avatar : CommunicationBridge
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  Avatar</td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_Alteruna_Avatar_Serialize">Serialize</a></td>
<td>Serializes transform and synchronizables.</td></tr>
<tr>
<td><a href="M_Alteruna_Avatar_Unserialize">Unserialize</a></td>
<td>Unserialize transform and synchronizables.</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_Avatar_IsMe">IsMe</a></td>
<td>Describes if this <code>Avatar</code> represents the local player or not.</td></tr>
<tr>
<td><a href="F_Alteruna_Avatar_IsPossessed">IsPossessed</a></td>
<td>True when possessed by a <code>User</code></td></tr>
<tr>
<td><a href="F_Alteruna_Avatar_Possessed">Possessed</a></td>
<td>On Avatar get posses by new <code>User</code>.</td></tr>
<tr>
<td><a href="F_Alteruna_Avatar_Possessor">Possessor</a></td>
<td><code>User</code> that posses the <code>Avatar</code></td></tr>
<tr>
<td><a href="F_Alteruna_Avatar_Unpossessed">Unpossessed</a></td>
<td>On Avatar unpossess.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
