# VoiceSynchronizable Class


Synchronizable component for voice chat.



## Definition
**Namespace:** <a href="N_Alteruna">Alteruna</a>  
**Assembly:** Alteruna.Trinity (in Alteruna.Trinity.dll) Version: 1.3.2

**C#**
``` C#
public class VoiceSynchronizable : Synchronizable
```

<table><tr><td><strong>Inheritance</strong></td><td><a href="https://learn.microsoft.com/dotnet/api/system.object" target="_blank" rel="noopener noreferrer">Object</a>  →  Object  →  Component  →  Behaviour  →  MonoBehaviour  →  <a href="T_Alteruna_CommunicationBridge">CommunicationBridge</a>  →  <a href="T_Alteruna_CommunicationBridgeUID">CommunicationBridgeUID</a>  →  <a href="T_Alteruna_Synchronizable">Synchronizable</a>  →  VoiceSynchronizable</td></tr>
</table>



## Constructors
<table>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable__ctor">VoiceSynchronizable</a></td>
<td> </td></tr>
</table>

## Properties
<table>
<tr>
<td><a href="P_Alteruna_VoiceSynchronizable_Activity">Activity</a></td>
<td>Value between 0 and 1 representing the activity of the microphone. 1 means that that the volume is above the silence threshold. 0 means that the volume is below the silence threshold and have been for at least SilenceTimeout.</td></tr>
<tr>
<td><a href="P_Alteruna_VoiceSynchronizable_DeviceName">DeviceName</a></td>
<td>Name of the input device.</td></tr>
<tr>
<td><a href="P_Alteruna_VoiceSynchronizable_IsActive">IsActive</a></td>
<td>True if the microphone is active and sending data.</td></tr>
<tr>
<td><a href="P_Alteruna_VoiceSynchronizable_IsSender">IsSender</a></td>
<td>True when object is possessed by local user and is recording. False when object acts as receiver.</td></tr>
<tr>
<td><a href="P_Alteruna_VoiceSynchronizable_LocalInputController">LocalInputController</a></td>
<td>Get the local input controller. The recording device is set to the default microphone.</td></tr>
<tr>
<td><a href="P_Alteruna_VoiceSynchronizable_PeakVolume">PeakVolume</a></td>
<td>Highest volume recorded this frame.</td></tr>
</table>

## Methods
<table>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_AssembleData">AssembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_AssembleData">Synchronizable.AssembleData(Writer, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_AvailableInputDevices">AvailableInputDevices</a></td>
<td>Get the list of available input devices.</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_ClearDevice">ClearDevice</a></td>
<td>Clear the microphone device and stop recording.</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_ClearDeviceLocal">ClearDeviceLocal</a></td>
<td>Clear the microphone device and stop recording.</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_DisassembleData">DisassembleData</a></td>
<td><br />(Overrides <a href="M_Alteruna_Synchronizable_DisassembleData">Synchronizable.DisassembleData(Reader, Byte)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_Possessed">Possessed</a></td>
<td><br />(Overrides <a href="M_Alteruna_CommunicationBridge_Possessed">CommunicationBridge.Possessed(Boolean, User)</a>)</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_SetDevice">SetDevice()</a></td>
<td>Set the default microphone as the recording device.</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_SetDevice_1">SetDevice(Int32)</a></td>
<td>Set the microphone device by index.</td></tr>
<tr>
<td><a href="M_Alteruna_VoiceSynchronizable_SetDevice_2">SetDevice(String)</a></td>
<td>Set the microphone device by name.</td></tr>
</table>

## Fields
<table>
<tr>
<td><a href="F_Alteruna_VoiceSynchronizable_PackageLossBuffer">PackageLossBuffer</a></td>
<td>Maximum number of unordered pending packages. When buffer count been meet, a package is considered lost and will be skipped. Will increase RAM usage.</td></tr>
<tr>
<td><a href="F_Alteruna_VoiceSynchronizable_PlaybackSource">PlaybackSource</a></td>
<td>Source for playback.</td></tr>
<tr>
<td><a href="F_Alteruna_VoiceSynchronizable_SendFrequency">SendFrequency</a></td>
<td>How often to send data from the buffer. Lower values will decrease latency but increase bandwidth.</td></tr>
<tr>
<td><a href="F_Alteruna_VoiceSynchronizable_SilenceCutoff">SilenceCutoff</a></td>
<td>Silence threshold. Values bellow this is considered silence.</td></tr>
<tr>
<td><a href="F_Alteruna_VoiceSynchronizable_SilenceTimeout">SilenceTimeout</a></td>
<td>Time in seconds to record after silence threshold is reached.</td></tr>
<tr>
<td><a href="F_Alteruna_VoiceSynchronizable_Volume">Volume</a></td>
<td>Playback volume.</td></tr>
</table>

## See Also


#### Reference
<a href="N_Alteruna">Alteruna Namespace</a>  
