# AppendScore&lt;T2&gt;(UInt16, T2) Method


Appends a score value for a specified user.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public void AppendScore<T2>(
	ushort userID,
	T2 value
)
where T2 : struct, new(), IConvertible

```



#### Parameters
<dl><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a></dt><dd>The userID for which the score is to be appended.</dd><dt>  T2</dt><dd>The score value to append.</dd></dl>

#### Type Parameters
<dl><dt /><dd /></dl>

#### Implements
<a href="M_Alteruna_Scoreboard_IScoreObject_AppendScore__1">IScoreObject.AppendScore(T)(UInt16, T)</a>  


## See Also


#### Reference
<a href="T_Alteruna_Scoreboard_ScoreObject_1">ScoreObject(T) Class</a>  
<a href="Overload_Alteruna_Scoreboard_ScoreObject_1_AppendScore">AppendScore Overload</a>  
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
