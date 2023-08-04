# HasSynchroniable Method
<blockquote><strong>Note: This API is now obsolete.</strong></blockquote>




Whether Alteruna Multiplayer currently has a Synchronizable with the specified UniqueID registered.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.3

**C#**
``` C#
[ObsoleteAttribute("Use IsRegistered instead.")]
public bool HasSynchroniable(
	Guid id
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.guid" target="_blank" rel="noopener noreferrer">Guid</a></dt><dd>The UniqueID of the Synchronizable to look up.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  
True if the Synchronizable exists, else false.

## See Also


#### Reference
<a href="T_Alteruna_Multiplayer">Multiplayer Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
