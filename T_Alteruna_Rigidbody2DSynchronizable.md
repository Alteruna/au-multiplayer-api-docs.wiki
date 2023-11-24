# Rigidbody2DSynchronizable Class


`Rigidbody2DSynchronizable` is a `Synchronizable` that synchronizes the state of a `Rigidbody2D` component.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.1

**C#**
``` C#
public class Rigidbody2DSynchronizable : SynchronizableCommon.RigidbodySynchronizableCommon
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  <a href="T_Alteruna_Synchronizable">Synchronizable</a>  →  <a href="T_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon">SynchronizableCommon.RigidbodySynchronizableCommon</a>  →  Rigidbody2DSynchronizable</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_Alteruna_Rigidbody2DSynchronizable_angularVelocity">angularVelocity</a></td>
<td><p>Angular velocity in degrees per second.</p></td></tr>
<tr>
<td><a href="P_Alteruna_Rigidbody2DSynchronizable_isKinematic">isKinematic</a></td>
<td><p>Controls whether physics affects the rigidbody.</p></td></tr>
<tr>
<td><a href="P_Alteruna_Rigidbody2DSynchronizable_position">position</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Rigidbody2DSynchronizable_rotation">rotation</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Rigidbody2DSynchronizable_velocity">velocity</a></td>
<td><p>Linear velocity of the Rigidbody in units per second.</p></td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_AddForce_1">AddForce(Vector2, ForceMode)</a></td>
<td>Adds a force to the Rigidbody.</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_AddForce">AddForce(Single, Single, ForceMode)</a></td>
<td>Adds a force to the Rigidbody.</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_AddTorque">AddTorque</a></td>
<td>Adds a torque to the rigidbody.</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_AssembleData">AssembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_AssembleData">SynchronizableCommon.RigidbodySynchronizableCommon.AssembleData(Writer, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_Awake">Awake</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_DisassembleData">DisassembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_DisassembleData">SynchronizableCommon.RigidbodySynchronizableCommon.DisassembleData(Reader, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_FixedUpdate">FixedUpdate</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_IsSleeping">IsSleeping</a></td>
<td>Is the rigidbody sleeping?<br />(Overrides <a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_IsSleeping">SynchronizableCommon.RigidbodySynchronizableCommon.IsSleeping()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_MovePosition">MovePosition</a></td>
<td><p>Moves the rigidbody to position.</p></td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_MoveRotation">MoveRotation</a></td>
<td><p>Rotates the Rigidbody to angle (given in degrees).</p></td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_OnCollisionEnter2D">OnCollisionEnter2D</a></td>
<td><br />(Overrides <a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_OnCollisionEnter2D">SynchronizableCommon.RigidbodySynchronizableCommon.OnCollisionEnter2D(Collision2D)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_Reset">Reset</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_Reset">Synchronizable.Reset()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_SetRotation">SetRotation</a></td>
<td><p>Sets the rotation of the Rigidbody2D to angle (given in degrees).</p></td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_Sleep">Sleep</a></td>
<td>Forces a rigidbody to sleep at least one frame.<br />(Overrides <a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_Sleep">SynchronizableCommon.RigidbodySynchronizableCommon.Sleep()</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Rigidbody2DSynchronizable_WakeUp">WakeUp</a></td>
<td>Forces a rigidbody to wake up.<br />(Overrides <a href="M_Alteruna_SynchronizableCommon_RigidbodySynchronizableCommon_WakeUp">SynchronizableCommon.RigidbodySynchronizableCommon.WakeUp()</a>)</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_Rigidbody2DSynchronizable_Rigidbody">Rigidbody</a></td>
<td> </td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
