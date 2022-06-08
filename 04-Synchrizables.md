## What is a Synchronizable? ##
Synchronizables are the core concept of exchanging application state between users in applications built with Alteruna Multiplayer. Synchronizables are Unity components that are attached to GameObjects and are collected and synchronized by the Alteruna Multiplayer package. For example, the TransformSynchronizable ensures that the GameObject’s transform component is synchronized between the users in a room and the SpawnerSynchronizable can instantiate objects on all clients in the Room simultaneously.

## What is a UniqueID? ##
Synchronizables are automatically assigned a unique global identifier (UniqueID) when they are first created. This ensures that all application instances can always identify the correct object to synchronize and prevent collisions.
You can inspect the assigned UniqueID in the inspector window for all objects that have Synchronizable components attached to them (Figure 4.1).

![image](https://user-images.githubusercontent.com/62545992/172623881-6bf8c2d9-d55d-449d-beaa-1bb0b9cb8b22.png)<br><sub>Figure 4.1</sub>

## How do I build my own Synchronizable? ##
Alteruna Multiplayer supports synchronization of virtually any data type or user-defined class as long as they can be serialized as a stream of bytes. Alteruna Multiplayer provides a framework for reading and writing the most common primitive data types in C#. It does support sending a series of bytes which open up for more complex data types to be synchronized as well.

Here is a detailed example of a Synchronizable.

````csharp
public class ExampleSynchronizable : Synchronizable
{
    // Data to be synchronized with other players in our playroom.
    public float SynchronizedFloat = 3.0f;

    // Used to store the previous version of our data so that we know when it has changed.
    private float _oldSynchronizedFloat;

    public override void DisassembleData(Reader reader, byte LOD)
    {
        // Set our data to the updated value we have recieved from another player.
        SynchronizedFloat = reader.ReadFloat();

        // Save the new data as our old data, otherwise we will immediatly think it changed again.
        _oldSynchronizedFloat = SynchronizedFloat;
    }

    public override void AssembleData(Writer writer, byte LOD)
    {
        // Write our data so that it can be sent to the other players in our playroom.
        writer.Write(SynchronizedFloat);
    }

    private void Update()
    {
        // If the value of our float has changed, sync it with the other players in our playroom.
        if (SynchronizedFloat != _oldSynchronizedFloat)
        {
            // Store the updated value
            _oldSynchronizedFloat = SynchronizedFloat;

            // Tell Alteruna Multiplayer that we want to commit our data.
            Commit();
        }

        // Update the Synchronizable
        base.SyncUpdate();
    }
}
````
<br><sub>Code snippet.1 shows an example of a custom Synchronizable that is included in the Unity package.</sub>


