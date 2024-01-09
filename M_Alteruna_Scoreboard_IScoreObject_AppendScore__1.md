# AppendScore&lt;T&gt; Method


Appends a score value for a specified user.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
void AppendScore<T>(
	ushort userID,
	T value
)
where T : struct, new(), IConvertible

```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a></dt><dd>The userID for which the score is to be appended.</dd><dt>  T</dt><dd>The score value to append.</dd></dl>

#### Type Parameters
<dl><dt /><dd>The type of the score value, must be a struct and implement IConvertible.</dd></dl>

## See Also


#### Reference
<a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject Interface</a>  
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
