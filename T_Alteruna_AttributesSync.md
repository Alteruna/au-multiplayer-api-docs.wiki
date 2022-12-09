# AttributesSync Class


Synchronize methods and fields using attributes.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.1.5

**C#**
``` C#
public class AttributesSync : CommunicationBridgeUID
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  AttributesSync</td></tr>
</table>



## Example
Here is how you can easily synchronize a field using attributes. There is a small performance overhead on using attributes instead of writing your own synchronizable. 

**C#**  
``` C#
class MyAttributesSyncClass : AttributesSync
{
    [SynchronizableField]
    public string MyString;
}
```


## Constructors
<table>
<tr>
<td><a href="M_Alteruna_AttributesSync__ctor">AttributesSync</a></td>
<td> </td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_AttributesSync_BroadcastRemoteMethod">BroadcastRemoteMethod(Int32, Object[])</a></td>
<td>Commits and Invoke a method with the <code>SynchronizableMethod</code> attribute on all users (exclusive) with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_BroadcastRemoteMethod_1">BroadcastRemoteMethod(String, Object[])</a></td>
<td>Invoke a method with the <code>SynchronizableMethod</code> attribute on all users (exclusive) with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_Commit">Commit</a></td>
<td>Send all changes to all users.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_GetMethodAttributeId">GetMethodAttributeId</a></td>
<td>Get id of method with the <code>SynchronizableMethod</code> attribute by name.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_InvokeRemoteMethod">InvokeRemoteMethod(Int32, UInt16, Object[])</a></td>
<td>Invoke a method with the <code>SynchronizableMethod</code> attribute on target user with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_InvokeRemoteMethod_1">InvokeRemoteMethod(Int32, UInt16[], Object[])</a></td>
<td>Invoke a method with the <code>SynchronizableMethod</code> attribute on target users with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_InvokeRemoteMethod_2">InvokeRemoteMethod(String, UInt16, Object[])</a></td>
<td>Invoke a method with the <code>SynchronizableMethod</code> attribute on target user with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_InvokeRemoteMethod_3">InvokeRemoteMethod(String, UInt16[], Object[])</a></td>
<td>Invoke a method with the <code>SynchronizableMethod</code> attribute on target users with given parameters.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_LateUpdate">LateUpdate</a></td>
<td>Handle changes fields.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_OnEnable">OnEnable</a></td>
<td>Register the object to the multiplayer component.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_Serialize">Serialize</a></td>
<td>Write changes to a <code>ITransportStreamWriter</code> processor.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_UncommittedFields">UncommittedFields</a></td>
<td>Check if there is any uncommitted changes to any fields.</td></tr>
<tr>
<td><a href="M_Alteruna_AttributesSync_Unserialize">Unserialize</a></td>
<td>Read changes from a <code>ITransportStreamReader</code> processor.</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_AttributesSync_Reliability">Reliability</a></td>
<td>Chose how to send data. Reliable or Unreliable</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
