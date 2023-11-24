# GetInt Method


Get int32 by key. If the key does not exist or the request fails, the default value will be returned. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_GetIntAsync">GetIntAsync(String, Int32)</a> instead.



## Definition
**Namespace:** <a href="N_Alteruna_Trinity">Alteruna.Trinity</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.1

**C#**
``` C#
public int GetInt(
	string key,
	int defaultValue = 0
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd> </dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>  (Optional)</dt><dd> </dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>

## See Also


#### Reference
<a href="T_Alteruna_Trinity_PersistenceStorage">PersistenceStorage Class</a>  
<a href="N_Alteruna_Trinity">Alteruna.Trinity Namespace</a>  
