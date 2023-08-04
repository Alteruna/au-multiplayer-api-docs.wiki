# Sync(Guid, IAdaptiveSerializable, List&lt;UInt16&gt;, Reliability) Method


Adds given UID and `IAdaptiveSerializable` to the service state's upcoming package to given users.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.3

**C#**
``` C#
public void Sync(
	Guid id,
	IAdaptiveSerializable serializable,
	List<ushort> users,
	Reliability reliability
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.guid" target="_blank" rel="noopener noreferrer">Guid</a></dt><dd>UID of a registered target.</dd><dt>  IAdaptiveSerializable</dt><dd>Handler of data read and write.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="https://learn.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a>)</dt><dd>Target users.</dd><dt>  Reliability</dt><dd>Reliability used for routing.</dd></dl>

## See Also


#### Reference
<a href="T_Alteruna_ServiceState">ServiceState Class</a>  
<a href="Overload_Alteruna_ServiceState_Sync">Sync Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
