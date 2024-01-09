# VoiceSynchronizable Fields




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
<a href="T_Alteruna_VoiceSynchronizable">VoiceSynchronizable Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
