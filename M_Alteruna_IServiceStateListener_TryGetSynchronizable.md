# TryGetSynchronizable Method


Get a IAdaptiveSerializable through its UniqueID.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
bool TryGetSynchronizable(
	Guid id,
	out IAdaptiveSerializable synchronizable
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.guid" target="_blank" rel="noopener noreferrer">Guid</a></dt><dd>The UniqueID of the Synchronizable to get.</dd><dt>  IAdaptiveSerializable</dt><dd>The Synchronizable or null.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  
True if the Synchronizable was found, else false.

## See Also


#### Reference
<a href="T_Alteruna_IServiceStateListener">IServiceStateListener Interface</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
