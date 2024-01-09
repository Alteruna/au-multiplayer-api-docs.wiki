# Service Class


Alteruna service class.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public class Service
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Service</td></tr>
</table>



## Properties
<table>
<tr>
<td><a href="P_Alteruna_Service_AvailableRooms">AvailableRooms</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Service_CurrentRoom">CurrentRoom</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Service_InRoom">InRoom</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Service_IsConnected">IsConnected</a></td>
<td> </td></tr>
<tr>
<td><a href="P_Alteruna_Service_UserInfo">UserInfo</a></td>
<td> </td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_Service_CreateRoom">CreateRoom</a></td>
<td>Create a new room.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_DestroyRoom">DestroyRoom(Room)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_DestroyRoom_1">DestroyRoom(UInt32)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_GetLastBlockResponse">GetLastBlockResponse</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_JoinMatchmaking">JoinMatchmaking()</a></td>
<td>Join a Room through matchmaking.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_JoinMatchmaking_1">JoinMatchmaking(UInt16)</a></td>
<td>Join a Room through matchmaking using a pin.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_JoinOnDemandRoom">JoinOnDemandRoom()</a></td>
<td>Create and Join a Room. The Room will close when the last player leaves the room.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_JoinOnDemandRoom_1">JoinOnDemandRoom(UInt32)</a></td>
<td>Join Room by id. The Room will close when the last player leaves the room.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_JoinRoom">JoinRoom(Room)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_JoinRoom_1">JoinRoom(Room, UInt16)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_LeaveCurrentRoom">LeaveCurrentRoom</a></td>
<td>Send to leave request to current room.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_LockRoom">LockRoom</a></td>
<td>Lock current room.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_RefreshAvailableRooms">RefreshAvailableRooms</a></td>
<td>Refresh the AvailableRooms list containing the currently available Rooms on the server.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_SetRoomName">SetRoomName</a></td>
<td>Rename currently joined room.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_Start">Start</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_UnlockRoom">UnlockRoom</a></td>
<td>Unlock current room.</td></tr>
<tr>
<td><a href="M_Alteruna_Service_Update">Update</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_VerifyApplicationID">VerifyApplicationID(Guid, LogBase)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Service_VerifyApplicationID_1">VerifyApplicationID(String, LogBase)</a></td>
<td> </td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_Service_ApplicationID">ApplicationID</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Service_ClientName">ClientName</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Service_DeviceType">DeviceType</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Service_LogLevel">LogLevel</a></td>
<td> </td></tr>
<tr>
<td><a href="F_Alteruna_Service_Statistics">Statistics</a></td>
<td> </td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
