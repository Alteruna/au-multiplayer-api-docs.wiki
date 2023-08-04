# PersistenceStorage Class


Works similar to Unity's PlayerPrefs, but stores data in cloud.



## Definition
**Namespace:** <a href="N_Alteruna_Trinity">Alteruna.Trinity</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.3

**C#**
``` C#
public class PersistenceStorage
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  PersistenceStorage</td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_Delete">Delete</a></td>
<td>Delete by key.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_DeleteAll">DeleteAll</a></td>
<td>Delete all.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_DeleteAllAsync">DeleteAllAsync</a></td>
<td>Delete all asynchronously.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_DeleteAsync">DeleteAsync</a></td>
<td>Delete by key asynchronously.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_GetFloat">GetFloat</a></td>
<td>Get float by key. If the key does not exist or the request fails, the default value will be returned. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_GetFloatAsync">GetFloatAsync(String, Single)</a> instead.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_GetFloatAsync">GetFloatAsync</a></td>
<td>Get float by key asynchronously. If the key does not exist or the request fails, the default value will be returned.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_GetInt">GetInt</a></td>
<td>Get int32 by key. If the key does not exist or the request fails, the default value will be returned. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_GetIntAsync">GetIntAsync(String, Int32)</a> instead.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_GetIntAsync">GetIntAsync</a></td>
<td>Get int32 by key asynchronously. If the key does not exist or the request fails, the default value will be returned.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_GetString">GetString</a></td>
<td>Get string by key. If the key does not exist or the request fails, the default value will be returned. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_GetStringAsync">GetStringAsync(String, String)</a> instead.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_GetStringAsync">GetStringAsync</a></td>
<td>Get string by key asynchronously. If the key does not exist or the request fails, the default value will be returned.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_HasKey">HasKey</a></td>
<td>Check if a key exists. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_HasKeyAsync">HasKeyAsync(String)</a> instead.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_HasKeyAsync">HasKeyAsync</a></td>
<td>Check if a key exists asynchronously.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_List">List</a></td>
<td>Get a dictionary of all keys and values. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_ListAsync">ListAsync(PersistenceStorage.StorageType)</a> instead.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_List32">List32</a></td>
<td>Get a dictionary of all 32-bit or lower keys as Int32 and values. If called on the main thread, consider using <a href="M_Alteruna_Trinity_PersistenceStorage_List32Async">List32Async()</a> instead.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_List32Async">List32Async</a></td>
<td>Get a dictionary of all 32-bit or lower keys as Int32 and values asynchronously.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_ListAsync">ListAsync</a></td>
<td>Get a dictionary of all keys and values asynchronously.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_SetFloat">SetFloat</a></td>
<td>Set float by key.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_SetFloatAsync">SetFloatAsync</a></td>
<td>Set float by key asynchronously.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_SetInt">SetInt</a></td>
<td>Set int by key.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_SetIntAsync">SetIntAsync</a></td>
<td>Set int by key asynchronously.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_SetString">SetString</a></td>
<td>Set string by key.</td></tr>
<tr>
<td><a href="M_Alteruna_Trinity_PersistenceStorage_SetStringAsync">SetStringAsync</a></td>
<td>Set string by key asynchronously.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna_Trinity">Alteruna.Trinity Namespace</a>  
