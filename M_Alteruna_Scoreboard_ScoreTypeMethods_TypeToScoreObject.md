# TypeToScoreObject Method


Converts a ScoreType to an IScoreObject with the specified name and capacity.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public static IScoreObject TypeToScoreObject(
	this ScoreType type,
	string name,
	int capacity = 1
)
```



#### Parameters
<dl><dt>  <a href="T_Alteruna_Scoreboard_ScoreType">ScoreType</a></dt><dd>The ScoreType to convert.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.string" target="_blank" rel="noopener noreferrer">String</a></dt><dd>The name for the new IScoreObject.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a>  (Optional)</dt><dd>The initial capacity for the ScoreObject, defaulting to 1.</dd></dl>

#### Return Value
<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a>  
An IScoreObject of the specified type, defaulting to `System.Object`.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_Alteruna_Scoreboard_ScoreType">ScoreType</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods" target="_blank" rel="noopener noreferrer">

Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_Alteruna_Scoreboard_ScoreTypeMethods">ScoreTypeMethods Class</a>  
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
