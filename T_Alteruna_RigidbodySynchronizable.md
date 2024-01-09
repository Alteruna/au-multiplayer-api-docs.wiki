# RigidbodySynchronizable Class


Control and synchronizes an object's position through physics simulation.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public class RigidbodySynchronizable : RigidbodySynchronizableCommon
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  <a href="T_Alteruna_Synchronizable">Synchronizable</a>  →  <a href="T_Alteruna_RigidbodySynchronizableCommon">RigidbodySynchronizableCommon</a>  →  RigidbodySynchronizable</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_Alteruna_RigidbodySynchronizable_angularVelocity">angularVelocity</a></td>
<td><p>The angular velocity vector of the rigidbody measured in radians per second.</p></td></tr>
<tr>
<td><a href="P_Alteruna_RigidbodySynchronizable_isKinematic">isKinematic</a></td>
<td>Controls whether physics affects the rigidbody.<br />(Overrides <a href="P_Alteruna_RigidbodySynchronizableCommon_isKinematic">RigidbodySynchronizableCommon.isKinematic</a>)</td></tr>
<tr>
<td><a href="P_Alteruna_RigidbodySynchronizable_position">position</a></td>
<td><p>The position of the rigidbody.</p></td></tr>
<tr>
<td><a href="P_Alteruna_RigidbodySynchronizable_rotation">rotation</a></td>
<td><p>The rotation of the Rigidbody.</p></td></tr>
<tr>
<td><a href="P_Alteruna_RigidbodySynchronizable_velocity">velocity</a></td>
<td><p>The velocity vector of the rigidbody. It represents the rate of change of Rigidbody position.</p></td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_AddForce_1">AddForce(Vector3, ForceMode)</a></td>
<td>Adds a force to the Rigidbody.</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_AddForce">AddForce(Single, Single, Single, ForceMode)</a></td>
<td>Adds a force to the Rigidbody.</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_AddTorque_1">AddTorque(Vector3, ForceMode)</a></td>
<td>Adds a torque to the rigidbody.</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_AddTorque">AddTorque(Single, Single, Single, ForceMode)</a></td>
<td>Adds a torque to the rigidbody.</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_AssembleData">AssembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_RigidbodySynchronizableCommon_AssembleData">RigidbodySynchronizableCommon.AssembleData(Writer, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_Awake">Awake</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_DisassembleData">DisassembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_RigidbodySynchronizableCommon_DisassembleData">RigidbodySynchronizableCommon.DisassembleData(Reader, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_FixedUpdate">FixedUpdate</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_IsSleeping">IsSleeping</a></td>
<td>Is the rigidbody sleeping?<br />(Overrides <a href="M_Alteruna_RigidbodySynchronizableCommon_IsSleeping">RigidbodySynchronizableCommon.IsSleeping()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_MovePosition">MovePosition</a></td>
<td><p>Moves the kinematic Rigidbody towards position.</p></td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_MoveRotation">MoveRotation</a></td>
<td><p>Rotates the rigidbody to rotation.</p></td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_OnCollisionEnter">OnCollisionEnter</a></td>
<td><br />(Overrides <a href="M_Alteruna_RigidbodySynchronizableCommon_OnCollisionEnter">RigidbodySynchronizableCommon.OnCollisionEnter(Collision)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_Reset">Reset</a></td>
<td><br />(Overrides <a href="M_Alteruna_RigidbodySynchronizableCommon_Reset">RigidbodySynchronizableCommon.Reset()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_SetPosition">SetPosition</a></td>
<td><p>Moves the kinematic Rigidbody to a new position.</p></td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_SetRotation">SetRotation</a></td>
<td><p>Set the rotation of the rigidbody to new rotation.</p></td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_Sleep">Sleep</a></td>
<td>Forces a rigidbody to sleep at least one frame.<br />(Overrides <a href="M_Alteruna_RigidbodySynchronizableCommon_Sleep">RigidbodySynchronizableCommon.Sleep()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_RigidbodySynchronizable_WakeUp">WakeUp</a></td>
<td>Forces a rigidbody to wake up.<br />(Overrides <a href="M_Alteruna_RigidbodySynchronizableCommon_WakeUp">RigidbodySynchronizableCommon.WakeUp()</a>)</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_RigidbodySynchronizable_Rigidbody">Rigidbody</a></td>
<td>Rigidbody to synchronize.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
[!:https://docs.unity3d.com/ScriptReference/Rigidbody.html]  
