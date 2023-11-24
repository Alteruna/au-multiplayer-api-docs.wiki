# AttributesSync.LocalBehavior Enumeration


Behaviour of local invocation of remote methods.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.1

**C#**
``` C#
public enum LocalBehavior
```



## Members
<table>
<tr>
<td>Disabled</td>
<td>0</td>
<td>Block invocation on sender.</td></tr>
<tr>
<td>Invoke</td>
<td>1</td>
<td>Invoke method when invoking <code>BroadcastRemoteMethod</code> or <code>InvokeRemoteMethod</code>.</td></tr>
<tr>
<td>Reply</td>
<td>2</td>
<td>Methods get called from the server. Making the sender experience the same delay as all other clients.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
