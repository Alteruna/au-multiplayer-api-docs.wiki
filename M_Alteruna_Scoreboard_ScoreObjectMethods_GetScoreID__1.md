# GetScoreID&lt;T&gt;(List&lt;IScoreObject&gt;, String) Method


Retrieves the ID of a ScoreObject of a specific type, identified by a key, from an array of IScoreObjects.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public static int GetScoreID<T>(
	this List<IScoreObject> scoreList,
	string key
)
where T : struct, new(), IConvertible

```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a>)</dt><dd>The array of IScoreObjects to search through.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>The key of the ScoreObject to find the ID for.</dd></dl>

#### Type Parameters
<dl><dt /><dd>The type of the ScoreObject to retrieve the ID for.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>  
The ID of the ScoreObject, if found.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## Exceptions
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.keynotfoundexception" target="_blank" rel="noopener noreferrer">KeyNotFoundException</a></td>
<td>Thrown if no score of the specified type with the given key is found.</td></tr>
</table>

## See Also


#### Reference
<a href="T_Alteruna_Scoreboard_ScoreObjectMethods">ScoreObjectMethods Class</a>  
<a href="Overload_Alteruna_Scoreboard_ScoreObjectMethods_GetScoreID">GetScoreID Overload</a>  
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
