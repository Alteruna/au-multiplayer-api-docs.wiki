# CommunicationBridge Class


Holds references and methods for communications with active `Multiplayer` component. Unlike `CommunicationBridgeUID`, this component does not have a unique identifier (UID).



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public abstract class CommunicationBridge : MonoBehaviour
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  CommunicationBridge</td></tr>
<tr><td><strong>Derived</strong></td><td><a href="T_Alteruna_Avatar">Alteruna.Avatar</a><br /><a href="T_Alteruna_CommunicationBridgeUID">Alteruna.CommunicationBridgeUID</a><br /><a href="T_Alteruna_InputSynchronizable">Alteruna.InputSynchronizable</a><br /><a href="T_Alteruna_Spawner">Alteruna.Spawner</a><br /><a href="T_Alteruna_UniqueAvatarChild">Alteruna.UniqueAvatarChild</a><br /><a href="T_Alteruna_UniqueAvatarColor">Alteruna.UniqueAvatarColor</a></td></tr>
</table>



## Example
The CommunicationBridge class can be used to get a Multiplayer reference and possession of avatars. 

**C#**  
``` C#
public class MyCommunicationBridge : CommunicationBridge
{
    private bool _isPossessed = false;
    private bool _isPossessor = false;
    private Avatar _avatar;

    // The possessed event is called after awake and before start when the avatar is initialized.
    public override void Possessed(bool isMe, User user)
    {
        _isPossessed = true;

        // also known as is owner
        _isPossessor = isMe;

        // Inside CommunicationBridge, we can access the Multiplayer component through the Multiplayer property.
        // We can use it to get the avatar for a user.
        _avatar = Multiplayer.GetAvatar(user.Index);
    }

    // When the player is removed form the game or the avatar is repossessed, we can manage it using the Unpossessed method.
    public override void Unpossessed()
    {
        _isPossessed = false;
        _isPossessor = false;
        _avatar = null;
    }
}
```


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

## Fields
<table>
<tr>
<td><a href="F_Alteruna_CommunicationBridge_Multiplayer">Multiplayer</a></td>
<td>Reference to Multiplayer controller component. sets in <code>OnEnable</code> unless hidden.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
<a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  
