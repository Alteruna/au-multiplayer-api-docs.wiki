# SetScore&lt;T&gt;(List&lt;IScoreObject&gt;, Int32, T, UInt16) Method


Sets the individual score for the specified score ID and userID.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public static void SetScore<T>(
	this List<IScoreObject> scoreList,
	int scoreId,
	T value,
	ushort userID
)
where T : struct, new(), IConvertible

```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a>)</dt><dd>The array of IScoreObjects.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a></dt><dd>The ID of the score object.</dd><dt>  T</dt><dd>The value to set for the specified userID.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a></dt><dd>The userID for which the score is to be set.</dd></dl>

#### Type Parameters
<dl><dt /><dd>The type of the score to set.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a>). When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## Exceptions
<table>
<tr>
<td>[!:InvalidTypeException]</td>
<td>Thrown if no score of the specified type with the given ID is found.</td></tr>
</table>

## See Also


#### Reference
<a href="T_Alteruna_Scoreboard_ScoreObjectMethods">ScoreObjectMethods Class</a>  
<a href="Overload_Alteruna_Scoreboard_ScoreObjectMethods_SetScore">SetScore Overload</a>  
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
