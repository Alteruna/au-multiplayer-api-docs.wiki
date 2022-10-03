# Synchronizable Methods




## Methods
<table>
<tr>
<td><a href="M_Alteruna_Synchronizable_AssembleData">AssembleData</a></td>
<td>Called by the <code>SynchronizableManager</code> after Commit() to collect the data to be synced before sending it.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Commit">Commit</a></td>
<td>This method informs the <code>SynchronizableManager</code> that this synchronizable has new data that needs to be synced.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_DisassembleData">DisassembleData</a></td>
<td>Called by the <code>SynchronizableManager</code> after recieving new data to be synced with this <code>Synchronizable</code>.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_GetUID">GetUID</a></td>
<td>Get the UniqueID of this <code>Synchronizable</code></td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_LockAquired">LockAquired</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_LockDenied">LockDenied</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_OverrideSynchronizableManager">OverrideSynchronizableManager</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_OverrideUID">OverrideUID</a></td>
<td>Override this <code>Synchronizables</code> current unique ID with a new Guid.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_ReleaseOwnership">ReleaseOwnership</a></td>
<td>Release ownership of this <code>Synchronizable so that others can take ownership of it.</code></td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Serialize">Serialize</a></td>
<td> </td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_SyncUpdate">SyncUpdate</a></td>
<td>Update the internals of the <code>Synchronizable</code>.</td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_TakeOwnership">TakeOwnership</a></td>
<td>Attempt to take ownership of this <code>Synchronizable</code></td></tr>
<tr>
<td><a href="M_Alteruna_Synchronizable_Unserialize">Unserialize</a></td>
<td> </td></tr>
</table>

## See Also


#### Reference
<a href="T_Alteruna_Synchronizable">Synchronizable Class</a>  
<a href="N_Alteruna">Alteruna Namespace</a>  
