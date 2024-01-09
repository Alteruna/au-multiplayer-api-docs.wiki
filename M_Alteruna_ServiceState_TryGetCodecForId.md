# TryGetCodecForId Method


Get a `AdaptiveSerializable` for a given codec id.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public bool TryGetCodecForId(
	Guid codecId,
	out IAdaptiveSerializable codec
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.guid" target="_blank" rel="noopener noreferrer">Guid</a></dt><dd>id</dd><dt>  IAdaptiveSerializable</dt><dd>The IAdaptiveSerializable or null.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.boolean" target="_blank" rel="noopener noreferrer">Boolean</a>  
True if the IAdaptiveSerializable was found, else false.

## See Also


#### Reference
<a href="T_Alteruna_ServiceState">ServiceState Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
