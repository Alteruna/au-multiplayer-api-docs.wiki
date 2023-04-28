# GetFloat Method


Get float by key. If the key does not exist or the request fails, the default value will be returned. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_GetFloatAsync">GetFloatAsync(String, Single)</a> instead.



## Definition
**Namespace:** <a href="N_Alteruna_Trinity">Alteruna.Trinity</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.1

**C#**
``` C#
public float GetFloat(
	string key,
	float defaultValue = 0f
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd> </dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a>  (Optional)</dt><dd> </dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a>

## See Also


#### Reference
<a href="T_Alteruna_Trinity_PersistenceStorage">PersistenceStorage Class</a>  
<a href="N_Alteruna_Trinity">Alteruna.Trinity Namespace</a>  
