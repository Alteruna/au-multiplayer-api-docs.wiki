# GetString Method


Get string by key. If the key does not exist or the request fails, the default value will be returned. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_GetStringAsync">GetStringAsync(String, String)</a> instead.



## Definition
**Namespace:** <a href="N_Alteruna_Trinity">Alteruna.Trinity</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.0

**C#**
``` C#
public string GetString(
	string key,
	string defaultValue = ""
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd> </dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>  (Optional)</dt><dd> </dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>

## See Also


#### Reference
<a href="T_Alteruna_Trinity_PersistenceStorage">PersistenceStorage Class</a>  
<a href="N_Alteruna_Trinity">Alteruna.Trinity Namespace</a>  
