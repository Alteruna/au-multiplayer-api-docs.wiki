# ScoreObjectMethods Class


Provides static extension methods for managing and manipulating score objects within a array of IScoreObjects.



## Definition
**Namespace:** <a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public static class ScoreObjectMethods
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  ScoreObjectMethods</td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_AddUser">AddUser</a></td>
<td>Adds a user with the specified userID to all IScoreObjects in the array.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_AppendScore__1">AppendScore(T)(List(IScoreObject), Int32, UInt16, T)</a></td>
<td>Appends a score value for a specified user, identified by an ID, in a ScoreObject from an array of IScoreObjects.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_AppendScore__1_1">AppendScore(T)(List(IScoreObject), String, UInt16, T)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_Deserialize">Deserialize</a></td>
<td>Deserializes and returns an IScoreObject from the reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_DeserializeList">DeserializeList</a></td>
<td>Deserializes and returns a array of IScoreObjects from the reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_DeserializeValue">DeserializeValue(List(IScoreObject), Reader, Int32, UInt16)</a></td>
<td>Deserializes the value of a specific IScoreObject identified by scoreID and userID from the reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_DeserializeValue_1">DeserializeValue(List(IScoreObject), Reader, String, UInt16)</a></td>
<td>Deserializes the value of a specific IScoreObject identified by name and userID from the reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_DeserializeValues">DeserializeValues(List(IScoreObject), Reader)</a></td>
<td>Deserializes the values of IScoreObjects in the array from the reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_DeserializeValues_1">DeserializeValues(List(IScoreObject), Reader, String)</a></td>
<td>Deserializes the values of a specific IScoreObject identified by name from the reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_DeserializeValues_2">DeserializeValues(List(IScoreObject), Reader, UInt16)</a></td>
<td>Deserializes the values of IScoreObjects in the array for a specific userID from the reader.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScore">GetScore(List(IScoreObject), String)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScore__1">GetScore(T)(List(IScoreObject), Int32)</a></td>
<td>Retrieves a ScoreObject by its ID from a array of IScoreObjects.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScore__1_2">GetScore(T)(List(IScoreObject), String)</a></td>
<td>Retrieves a ScoreObject of a specific type from a array of IScoreObjects.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScore__1_1">GetScore(T)(List(IScoreObject), Int32, UInt16)</a></td>
<td>Retrieves the score of type T for the given score ID and userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScore__1_3">GetScore(T)(List(IScoreObject), String, UInt16)</a></td>
<td>Retrieves the score of type T for the given key and userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScoreID">GetScoreID(List(IScoreObject), IScoreObject)</a></td>
<td>Retrieves the ID of a given IScoreObject from an array of IScoreObjects.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScoreID_1">GetScoreID(List(IScoreObject), String)</a></td>
<td>Retrieves the ID of a ScoreObject identified by a key from an array of IScoreObjects.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_GetScoreID__1">GetScoreID(T)(List(IScoreObject), String)</a></td>
<td>Retrieves the ID of a ScoreObject of a specific type, identified by a key, from an array of IScoreObjects.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SerializeList">SerializeList</a></td>
<td>Serializes the array of IScoreObjects.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SerializeValue">SerializeValue(List(IScoreObject), Writer, Int32, UInt16)</a></td>
<td>Serializes the value of a specific IScoreObject identified by scoreID and userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SerializeValue_1">SerializeValue(List(IScoreObject), Writer, String, UInt16)</a></td>
<td>Serializes the value of a specific IScoreObject identified by name and userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SerializeValues">SerializeValues(List(IScoreObject), Writer)</a></td>
<td>Serializes the values of the IScoreObjects in the array.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SerializeValues_1">SerializeValues(List(IScoreObject), Writer, String)</a></td>
<td>Serializes the values of a specific IScoreObject identified by name.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SerializeValues_2">SerializeValues(List(IScoreObject), Writer, UInt16)</a></td>
<td>Serializes the values of IScoreObjects in the array for a specific userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SetScore__1_1">SetScore(T)(List(IScoreObject), Int32, T[])</a></td>
<td>Sets the score for the specified score ID with the given array of values.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SetScore__1_3">SetScore(T)(List(IScoreObject), String, T[])</a></td>
<td>Sets the score for the specified key with the given array of values.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SetScore__1">SetScore(T)(List(IScoreObject), Int32, T, UInt16)</a></td>
<td>Sets the individual score for the specified score ID and userID.</td></tr>
<tr>
<td><a href="M_Alteruna_Scoreboard_ScoreObjectMethods_SetScore__1_2">SetScore(T)(List(IScoreObject), String, T, UInt16)</a></td>
<td>Sets the individual score for the specified key and userID.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna_Scoreboard">Alteruna.Scoreboard Namespace</a>  
