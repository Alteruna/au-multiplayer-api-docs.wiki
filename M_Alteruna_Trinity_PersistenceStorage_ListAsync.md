# ListAsync Method


Get a dictionary of all keys and values asynchronously.



## Definition
**Namespace:** <a href="N_Alteruna_Trinity">Alteruna.Trinity</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public Task<Dictionary<string, string>> ListAsync(
	PersistenceStorage.StorageType type = PersistenceStorage.StorageType.ALL
)
```



#### Parameters
<dl><dt>  <a href="T_Alteruna_Trinity_PersistenceStorage_StorageType">PersistenceStorage.StorageType</a>  (Optional)</dt><dd> </dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.threading.tasks.task-1" target="_blank" rel="noopener noreferrer">Task</a>(<a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.dictionary-2" target="_blank" rel="noopener noreferrer">Dictionary</a>(<a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>, <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a>))  
Dictionary of keys and values.

## See Also


#### Reference
<a href="T_Alteruna_Trinity_PersistenceStorage">PersistenceStorage Class</a>  
<a href="N_Alteruna_Trinity">Alteruna.Trinity Namespace</a>  
