# AddForce(Single, Single, Single, ForceMode) Method


Adds a force to the Rigidbody.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.1.7

**C#**
``` C#
public void AddForce(
	float x,
	float y,
	float z,
	ForceMode mode = ForceMode.Force
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a></dt><dd>Size of force along the world x-axis.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a></dt><dd>Size of force along the world y-axis.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a></dt><dd>Size of force along the world z-axis.</dd><dt>  ForceMode  (Optional)</dt><dd>Type of force to apply.</dd></dl>

## Example
This example applies an Impulse force along the Z axis to the GameObject's Rigidbody. 

**C#**  
``` C#
using UnityEngine;
public class Example : MonoBehaviour
{
    public float thrust = 1.0f;
    public RigidbodySynchronizable rb;

    void Start()
    {
        rb.AddForce(0, 0, thrust, ForceMode.Impulse);
    }
}
```


## See Also


#### Reference
<a href="T_Alteruna_RigidbodySynchronizable">RigidbodySynchronizable Class</a>  
<a href="Overload_Alteruna_RigidbodySynchronizable_AddForce">AddForce Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
[!:https://docs.unity3d.com/ScriptReference/Rigidbody.AddForce.html]  
