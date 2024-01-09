# Sync(CommunicationBridgeUID, List&lt;UInt16&gt;, Reliability) Method


Synchronize a specific Synchronizable through Alteruna Multiplayer.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public void Sync(
	CommunicationBridgeUID communicationBridgeUid,
	List<ushort> users,
	Reliability reliability = Reliability.Unreliable
)
```



#### Parameters
<dl><dt>  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a></dt><dd>Class inherent from CommunicationBridgeUID.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.collections.generic.list-1" target="_blank" rel="noopener noreferrer">List</a>(<a href="https://learn.microsoft.com/dotnet/api/system.uint16" target="_blank" rel="noopener noreferrer">UInt16</a>)</dt><dd>The Users to synchronize the Synchronizable to.</dd><dt>  Reliability  (Optional)</dt><dd>The reliability of the packet.</dd></dl>

## See Also


#### Reference
<a href="T_Alteruna_Multiplayer">Multiplayer Class</a>  
<a href="Overload_Alteruna_Multiplayer_Sync">Sync Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
