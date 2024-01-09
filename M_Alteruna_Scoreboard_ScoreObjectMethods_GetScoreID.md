# GetScoreID(List&lt;IScoreObject&gt;, IScoreObject) Method


Retrieves the ID of a given IScoreObject from an array of IScoreObjects.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public static int GetScoreID(
	this List<IScoreObject> scoreList,
	IScoreObject score
)
```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a>)</dt><dd>The array of IScoreObjects to search through.</dd><dt>  <a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a></dt><dd>The IScoreObject to find the ID for.</dd></dl>

#### Return Value
<a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>  
The ID of the specified IScoreObject, if found.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## Exceptions
<table>
<tr>
<td><a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.keynotfoundexception" target="_blank" rel="noopener noreferrer">KeyNotFoundException</a></td>
<td>Thrown if the IScoreObject is not found in the array.</td></tr>
</table>

## See Also


#### Reference
<a href="T_Alteruna_Scoreboard_ScoreObjectMethods">ScoreObjectMethods Class</a>  
<a href="Overload_Alteruna_Scoreboard_ScoreObjectMethods_GetScoreID">GetScoreID Overload</a>  
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
