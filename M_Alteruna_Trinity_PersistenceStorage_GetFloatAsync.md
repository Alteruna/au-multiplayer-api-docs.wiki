# GetFloatAsync Method


Get float by key asynchronously. If the key does not exist or the request fails, the default value will be returned.



## Definition
**Namespace:** <a href="N_Alteruna_Trinity">Alteruna.Trinity</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public Task<float> GetFloatAsync(
	string key,
	float defaultValue = 0f
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd> </dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a>  (Optional)</dt><dd> </dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="https://learn.microsoft.com/dotnet/api/system.single" target="_blank" rel="noopener noreferrer">Single</a>)

## See Also


#### Reference
<a href="T_Alteruna_Trinity_PersistenceStorage">PersistenceStorage Class</a>  
<a href="N_Alteruna_Trinity">Alteruna.Trinity Namespace</a>  
