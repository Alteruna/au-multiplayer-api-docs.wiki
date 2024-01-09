# InterpolationTransformSynchronizable Class


Interpolate transform position and rotation using selected interpolation method.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public class InterpolationTransformSynchronizable : Synchronizable
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  <a href="T_Alteruna_Synchronizable">Synchronizable</a>  →  InterpolationTransformSynchronizable</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_Alteruna_InterpolationTransformSynchronizable_position">position</a></td>
<td><p>The world space position of the Transform.</p><p>

On set, moves position.</p></td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_AssembleData">AssembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_AssembleData">Synchronizable.AssembleData(Writer, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_Awake">Awake</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_DisassembleData">DisassembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_DisassembleData">Synchronizable.DisassembleData(Reader, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_FixedUpdate">FixedUpdate</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_MovePosition">MovePosition</a></td>
<td><p>Moves the transform towards position.</p></td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_MoveRotation">MoveRotation(Quaternion)</a></td>
<td><p>Rotates the transform to rotation.</p></td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_MoveRotation_1">MoveRotation(Vector3)</a></td>
<td><p>Rotates the transform to rotation.</p></td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_OnValidate">OnValidate</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_Reset">Reset</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_Reset">Synchronizable.Reset()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_SetInterpolationMethod">SetInterpolationMethod</a></td>
<td><p>Set interpolation method of interpolation transform synchronizable to interpolation method</p></td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_SetLocalBehaviour">SetLocalBehaviour</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_SetPosition">SetPosition</a></td>
<td><p>Sets the transform to a position.</p></td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_SetRotation">SetRotation(Quaternion)</a></td>
<td><p>Set the rotation the transform to rotation.</p></td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_SetRotation_1">SetRotation(Vector3)</a></td>
<td><p>Set the rotation the transform to rotation.</p></td></tr>
<tr>
<td><a href="M_Alteruna_InterpolationTransformSynchronizable_Update">Update</a></td>
<td> </td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_InterpolationTransformSynchronizable_ClientPrediction">ClientPrediction</a></td>
<td>Enabling this can reduces the perceived latency. It is intended to be used when <code>MovePosition</code> is frequently called.</td></tr>
<tr>
<td><a href="F_Alteruna_InterpolationTransformSynchronizable_InterpolationMethod">InterpolationMethod</a></td>
<td>Behavior of transform</td></tr>
<tr>
<td><a href="F_Alteruna_InterpolationTransformSynchronizable_LocalBehaviour">LocalBehaviour</a></td>
<td>Behavior of transform when set locally.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
