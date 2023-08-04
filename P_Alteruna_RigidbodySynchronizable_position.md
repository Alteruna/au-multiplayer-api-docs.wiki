# position Property



The position of the rigidbody.




## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.3

**C#**
``` C#
public Vector3 position { get; set; }
```



#### Property Value
Vector3

## Example
Rigidbody.position allows you to get and set the position of a Rigidbody using the physics engine. If you change the position of a Rigibody using Rigidbody.position, the transform will be updated after the next physics simulation step. This is faster than updating the position using Transform.position, as the latter will cause all attached Colliders to recalculate their positions relative to the Rigidbody. If you want to continuously move a rigidbody use MovePosition instead, which takes interpolation into account.

## See Also


#### Reference
<a href="T_Alteruna_RigidbodySynchronizable">RigidbodySynchronizable Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
<a href="M_Alteruna_RigidbodySynchronizable_MovePosition">MovePosition(Vector3)</a>  
