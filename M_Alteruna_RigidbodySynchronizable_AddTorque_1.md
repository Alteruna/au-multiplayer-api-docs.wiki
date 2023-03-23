# AddTorque(Vector3, ForceMode) Method


Adds a torque to the rigidbody.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.0

**C#**
``` C#
public void AddTorque(
	Vector3 torque,
	ForceMode mode = ForceMode.Force
)
```



#### Parameters
<dl><dt>  Vector3</dt><dd>Torque vector in world coordinates.</dd><dt>  ForceMode  (Optional)</dt><dd>The type of torque to apply.</dd></dl>

## Example
Force can be applied only to an active rigidbody. If a GameObject is inactive, AddTorque has no effect. 

**C#**  
``` C#
// Rotate an object around its Y (upward) axis in response to
// left/right controls.
using UnityEngine;
using System.Collections;

public class ExampleClass : MonoBehaviour
{
    public float torque;
    public RigidbodySynchronizable rb;

    void FixedUpdate()
    {
        float turn = Input.GetAxis("Horizontal");
        rb.AddTorque(transform.up * torque * turn);
    }
}
```


## See Also


#### Reference
<a href="T_Alteruna_RigidbodySynchronizable">RigidbodySynchronizable Class</a>  
<a href="Overload_Alteruna_RigidbodySynchronizable_AddTorque">AddTorque Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
[!:https://docs.unity3d.com/ScriptReference/Rigidbody.AddTorque.html]  
