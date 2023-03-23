# AddForce(Vector3, ForceMode) Method


Adds a force to the Rigidbody.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.0

**C#**
``` C#
public void AddForce(
	Vector3 force,
	ForceMode mode = ForceMode.Force
)
```



#### Parameters
<dl><dt>  Vector3</dt><dd>Force vector in world coordinates.</dd><dt>  ForceMode  (Optional)</dt><dd>Type of force to apply.</dd></dl>

## Example
Force is applied continuously along the direction of the force vector. Specifying the ForceMode mode allows the type of force to be changed to an Acceleration, Impulse or Velocity Change. 

**C#**  
``` C#
using UnityEngine;
public class Example : MonoBehaviour
{
    public RigidbodySynchronizable RigidbodySync;
    public float m_Thrust = 20f;

    void FixedUpdate()
    {
        if (Input.GetButton("Jump"))
        {
            //Apply a force to this Rigidbody in direction of this GameObjects up axis
            RigidbodySync.AddForce(transform.up * m_Thrust);
        }
    }
}
```


## See Also


#### Reference
<a href="T_Alteruna_RigidbodySynchronizable">RigidbodySynchronizable Class</a>  
<a href="Overload_Alteruna_RigidbodySynchronizable_AddForce">AddForce Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
[!:https://docs.unity3d.com/ScriptReference/Rigidbody.AddForce.html]  
