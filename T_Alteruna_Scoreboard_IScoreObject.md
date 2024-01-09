# IScoreObject Interface


Defines the interface for a score object, providing methods for managing and serializing score data.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public interface IScoreObject
```



## Properties
<table>
<tr>
<td><a href="P_Alteruna_Scoreboard_IScoreObject_Key">Key</a></td>
<td>Gets the key associated with the score object.</td></tr>
<tr>
<td><a href="P_Alteruna_Scoreboard_IScoreObject_OnChanged">OnChanged</a></td>
<td>Action invoked when a value in the score object is changed.</td></tr>
<tr>
<td><a href="P_Alteruna_Scoreboard_IScoreObject_Size">Size</a></td>
<td>Get or set the size of the value array. Size need to be as large as the highest index user in room.</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_AddUser">AddUser</a></td>
<td>Adds a new user with the specified userID to the score object.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_AppendScore__1">AppendScore(T)</a></td>
<td>Appends a score value for a specified user.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_DeserializeValue">DeserializeValue</a></td>
<td>Deserializes a single value identified by the userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_DeserializeValues">DeserializeValues</a></td>
<td>Deserializes all values using the provided reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_Get">Get</a></td>
<td>Retrieves an object corresponding to the given ID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_Serialize">Serialize</a></td>
<td>Serializes the score object using the provided writer.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_SerializeValue">SerializeValue</a></td>
<td>Serializes a single value identified by the userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_SerializeValues">SerializeValues</a></td>
<td>Serializes all values using the provided writer.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_Set">Set</a></td>
<td>Sets the value for the given ID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_IScoreObject_ToString">ToString</a></td>
<td>Returns a string representation of the score object for the specified userID.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
