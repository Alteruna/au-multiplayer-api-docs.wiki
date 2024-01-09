# Decompress Method


Compresses the data already written to the writer. If StartCompress has not been called, the data will be compressed from the start of the writer.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public void Decompress(
	CompressionMethod method = CompressionMethod.GZip
)
```



#### Parameters
<dl><dt>  <a href="T_Alteruna_Trinity_PacketProcessing_CompressionMethod">CompressionMethod</a>  (Optional)</dt><dd>Compression method used.</dd></dl>

## See Also


#### Reference
<a href="T_Alteruna_Reader">Reader Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
<a href="T_Alteruna_Trinity_PacketProcessing_CompressionMethod">CompressionMethod</a>  
StartCompress()  
EndCompress(CompressionMethod)  
