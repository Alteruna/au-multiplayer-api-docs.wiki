# Reader Class


Class `Writer` is used to write data to be sent to other Users through a `Synchronizable`.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public class Reader
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Reader</td></tr>
</table>



## Methods
<table>
<tr>
<td><a href="M_Alteruna_Reader_Decompress">Decompress</a></td>
<td>Compresses the data already written to the writer. If StartCompress has not been called, the data will be compressed from the start of the writer.</td></tr>
<tr>
<td><a href="M_Alteruna_Reader_DeserializePackedString__1">DeserializePackedString(T)</a></td>
<td>Unpacks a string that has been packed using [!:SerializeAsString&lt;T&gt;].</td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadBool">ReadBool</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadByte">ReadByte</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadByteArray">ReadByteArray</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadFloat">ReadFloat</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadGeneric__1">ReadGeneric(T)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadGuid">ReadGuid</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadInt">ReadInt</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadObject">ReadObject()</a></td>
<td><strong>Obsolete.</strong></td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadObject_1">ReadObject(Type)</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadObject__1">ReadObject(T)()</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadShort">ReadShort</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadString">ReadString</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadUint">ReadUint</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Reader_ReadUshort">ReadUshort</a></td>
<td> </td></tr>
</table>

## Extension Methods
<table>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadBounds">ReadBounds</a></td>
<td>Read Bounds from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadBoundsInt">ReadBoundsInt</a></td>
<td>Read BoundsInt from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadColor">ReadColor</a></td>
<td>Read Color from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadColor32">ReadColor32</a></td>
<td>Read Color32 from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Encryption_ReadEncrypted">ReadEncrypted</a></td>
<td><br />(Defined by <a href="T_Alteruna_Encryption">Encryption</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_Encryption_ReadEncrypted__1">ReadEncrypted(T)</a></td>
<td><br />(Defined by <a href="T_Alteruna_Encryption">Encryption</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadPlane">ReadPlane</a></td>
<td>Read Plane from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadPose">ReadPose</a></td>
<td>Read Pose from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadQuaternion">ReadQuaternion</a></td>
<td>Read Quaternion from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadRay">ReadRay</a></td>
<td>Read Ray from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadRay2D">ReadRay2D</a></td>
<td>Read Ray2D from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadRect">ReadRect</a></td>
<td>Read Rect from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadRectInt">ReadRectInt</a></td>
<td>Read RectInt from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadVector2">ReadVector2</a></td>
<td>Read Vector2 from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadVector2Int">ReadVector2Int</a></td>
<td>Read Vector2Int from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadVector3">ReadVector3</a></td>
<td>Read Vector3 from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadVector3Int">ReadVector3Int</a></td>
<td>Read Vector3Int from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_UnityReader_ReadVector4">ReadVector4</a></td>
<td>Read Vector4 from a Reader.<br />(Defined by <a href="T_Alteruna_UnityReader">UnityReader</a>)</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
ITransportStreamReader  
<a href="T_Alteruna_Writer">Writer</a>  
