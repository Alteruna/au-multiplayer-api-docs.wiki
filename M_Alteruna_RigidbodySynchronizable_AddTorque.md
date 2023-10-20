# AddTorque(Single, Single, Single, ForceMode) Method


Adds a torque to the rigidbody.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.0

**C#**
``` C#
public void AddTorque(
	float x,
	float y,
	float z,
	ForceMode mode = ForceMode.Force
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a></dt><dd>Size of torque along the world x-axis.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a></dt><dd>Size of torque along the world y-axis.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a></dt><dd>Size of torque along the world z-axis.</dd><dt>  ForceMode  (Optional)</dt><dd>The type of torque to apply.</dd></dl>

## Example
Force can be applied only to an active rigidbody. If a GameObject is inactive, AddTorque has no effect. Wakes up the Rigidbody by default. If the torque size is zero then the Rigidbody will not be woken up.

## See Also


#### Reference
<a href="T_Alteruna_RigidbodySynchronizable">RigidbodySynchronizable Class</a>  
<a href="Overload_Alteruna_RigidbodySynchronizable_AddTorque">AddTorque Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
[!:https://docs.unity3d.com/ScriptReference/Rigidbody.AddTorque.html]  
