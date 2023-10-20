# Sync(Guid, IAdaptiveSerializable, Reliability) Method


Serialize and route a package.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.0

**C#**
``` C#
public void Sync(
	Guid id,
	IAdaptiveSerializable serializable,
	Reliability reliability
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.guid" target="_blank" rel="noopener noreferrer">Guid</a></dt><dd>UID of a registered target.</dd><dt>  IAdaptiveSerializable</dt><dd>Handler of data read and write.</dd><dt>  Reliability</dt><dd>Reliability used for routing.</dd></dl>

## See Also


#### Reference
<a href="T_Alteruna_ServiceState">ServiceState Class</a>  
<a href="Overload_Alteruna_ServiceState_Sync">Sync Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
