# SyncedKey.KeyMode Enumeration


Key behavior mode



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.2.3

**C#**
``` C#
public enum KeyMode
```



## Members
<table>
<tr>
<td>DoubleTap</td>
<td>0</td>
<td>True during the frame the user pressing down the key for the second time withing time defined in <code>DoubleTapTime</code>.</td></tr>
<tr>
<td>KeyDown</td>
<td>1</td>
<td>True during the frame the user starts pressing down the key.</td></tr>
<tr>
<td>KeyPress</td>
<td>2</td>
<td>True while the user holds down the key.</td></tr>
<tr>
<td>KeyUp</td>
<td>3</td>
<td>True during the frame the user releases the key.</td></tr>
<tr>
<td>ToggleDoubleTap</td>
<td>4</td>
<td>True during the frame the user pressing down the key for the second time withing time defined in <code>DoubleTapTime</code>.</td></tr>
<tr>
<td>ToggleKeyDown</td>
<td>5</td>
<td>Toggles the value when user starts pressing down the key.</td></tr>
<tr>
<td>ToggleKeyUp</td>
<td>6</td>
<td>Toggles the value when user releases the key.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
