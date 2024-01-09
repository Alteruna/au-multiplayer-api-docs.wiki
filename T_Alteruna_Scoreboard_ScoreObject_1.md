# ScoreObject&lt;T&gt; Class


Represents a score object holding a list of values of type T. This class manages the storage, retrieval, and manipulation of score data.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public class ScoreObject<T> : IScoreObject
where T : struct, new(), IConvertible

```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  ScoreObject(T)</td></tr>
<tr><td><strong>Implements</strong></td><td><a href="T_Alteruna_Scoreboard_IScoreObject">IScoreObject</a></td></tr>
</table>



#### Type Parameters
<dl><dt /><dd>The type of the score data.</dd></dl>

## Constructors
<table>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1__ctor">ScoreObject(T)(String)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1__ctor_1">ScoreObject(T)(String, T[])</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1__ctor_2">ScoreObject(T)(String, T[], Func(T, T, T))</a></td>
<td> </td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Alteruna_Scoreboard_ScoreObject_1_Key">Key</a></td>
<td>Gets the key associated with the score object.</td></tr>
<tr>
<td><a href="P_Alteruna_Scoreboard_ScoreObject_1_OnChanged">OnChanged</a></td>
<td>Action invoked when a value in the score object is changed.</td></tr>
<tr>
<td><a href="P_Alteruna_Scoreboard_ScoreObject_1_Value">Value</a></td>
<td>Gets or sets the list of values. Setting this property invokes OnChanged.</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_AppendScore">AppendScore(UInt16, T)</a></td>
<td>Appends a score value for a specified user.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_AppendScore__1">AppendScore(T2)(UInt16, T2)</a></td>
<td>Appends a score value for a specified user.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_DeserializeValues">DeserializeValues</a></td>
<td>Deserializes all values using the provided reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_Get">Get</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_SerializeValues">SerializeValues</a></td>
<td>Serializes all values using the provided writer.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_Set_1">Set(UInt16, T)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_Set">Set(UInt16, Object)</a></td>
<td>Sets the value for the given ID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObject_1_ToString">ToString</a></td>
<td><br />(Overrides <a href="https://learn.microsoft.com/dotnet/api/system.object.tostring#system-object-tostring" target="_blank" rel="noopener noreferrer">Object.ToString()</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
