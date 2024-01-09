# SendToBucket(CommunicationBridgeUID, Int32, Reliability) Method


Synchronize a specific CommunicationBridgeUID to all Users within a specific bucket.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public void SendToBucket(
	CommunicationBridgeUID communicationBridgeUid,
	int bucketIndex,
	Reliability reliability = Reliability.Unreliable
)
```



#### Parameters
<dl><dt>  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a></dt><dd>Class inherent from CommunicationBridgeUID.</dd><dt>  <a href="https://learn.microsoft.com/dotnet/api/system.int32" target="_blank" rel="noopener noreferrer">Int32</a></dt><dd>The index of the bucket to synchronize the Synchronizable in.</dd><dt>  Reliability  (Optional)</dt><dd> </dd></dl>

## See Also


#### Reference
<a href="T_Alteruna_Multiplayer">Multiplayer Class</a>  
<a href="Overload_Alteruna_Multiplayer_SendToBucket">SendToBucket Overload</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
