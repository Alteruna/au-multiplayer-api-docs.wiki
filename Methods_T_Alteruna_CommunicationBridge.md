# CommunicationBridge Methods




## Methods
<table>
<tr>
<td><a href="M_Alteruna_CommunicationBridge_OnEnable">OnEnable</a></td>
<td>Collects <code>Multiplayer</code> reference.</td></tr>
<tr>
<td><a href="M_Alteruna_CommunicationBridge_Possessed">Possessed</a></td>
<td>Called when <code>Avatar</code> is possessed by a user.</td></tr>
<tr>
<td><a href="M_Alteruna_CommunicationBridge_Reset">Reset</a></td>
<td>We set the <code>Multiplayer</code> reference when component is reset inorder to save performance in the spawn frame.</td></tr>
<tr>
<td><a href="M_Alteruna_CommunicationBridge_SetMultiplayerComponent">SetMultiplayerComponent</a></td>
<td>If the <code>Multiplayer</code> reference is null, set it to active <code>Multiplayer</code> component. 

## Example


**C#**  
``` C#
void OnEnable() => SetMultiplayerComponent();
```
<code>SetMultiplayerComponent</code> call it in <code>OnEnable</code> unless hidden.</td></tr>
<tr>
<td><a href="M_Alteruna_CommunicationBridge_Unpossessed">Unpossessed</a></td>
<td>Called when <code>Avatar</code> gets unpossessed.</td></tr>
</table>

## See Also


#### Reference
<a href="T_Alteruna_CommunicationBridge">CommunicationBridge Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
