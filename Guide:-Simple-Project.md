In this part, we are going to be hosting a game, spawn in players, and allow them to move around freely. 
All source code is available.

## Setup
Information such as links and license agreements is available on the Alteruna discord server.

Follow the steps in [00](https://github.com/Alteruna/au-multiplayer-docs/wiki/00-Get-Alteruna-Multiplayer) and [01](https://github.com/Alteruna/au-multiplayer-docs/wiki/01---Activate-Your-License)
1. Create a new Unity project (Unity 2020.3 or later).
2. Import `AlterunaTrinityCloudPilot.unitypackage` by pressing `Assets` -> `Import Package` -> `Custom Package...`,<br>find and open the file, and then chose import.

![](https://i.imgur.com/rOCWSEw.png)

## Matchmaking
We are going to use the matchmaking system to connect and create games.<br>
This is easily done by adding the matchmaking prefab to the scene.<br>
Assuming you completed setup step 1 and 2, the matchmaking prefab `MatchMakingMenu` can be found in `Assets\Trinity\Prefabs\MatchMakingMenu\`.

1. Create an empty game object to the scene and name it "Trinity".
2. Add the Trinity component to it by pressing `Add Component` and typing "Trinity" in the search bar followed by pressing enter.
3. On the Trinity component, press `Generate New Application ID`.
4. Add the `MatchMakingMenu` prefab to the scene.
5. In MatchMakingMenu, in the component Matchmaking Menu. Drag and drop the Trinity object to the first field named "Trinity".
6. Add a EventSystem object to the MatchMakingMenu. (EventSystem can be found the add menu under UI.)

If you have done everything correctly you should have something that looks like this:

![](https://i.imgur.com/NGLmJu6.png)

In order to get machmaking to work you need to add a license. this can be done by modifying the Trinity scrip. on the last row in start, type `AddLicense("0123-4567-89AB-CDEF");` but with a real license key.

Pressing play should give you a menu where you can find matches. You can try to build and run so that you're running two games and see that when both try to find a public match, they will connect to the same playroom.

## Synchronizables
There is two things we need to sync, player transforms and player creation.<br>
The player transforms is the simplest out of these, so lets start there.

```cs
public class Transform2DSynchronization : Synchronizable
{
	//store the transform of the object in a local variable inorder to save performance.
	private Transform _localTransform;

	//get the transform when script is instantiated.
	private void Awake() => _localTransform = transform;

	//When calling Commit(), this method will be called.
	public override void DisassembleData(Reader reader)
	{
		// Position
		_localTransform.localPosition =
			new Vector3(reader.ReadFloat(), reader.ReadFloat(), 0);

		// Rotation
		_localTransform.rotation =
			Quaternion.Euler(0, 0, reader.ReadFloat());
	}

	//When another player calls Commit() on this object, this method will be called.
	public override void AssembleData(Writer writer)
	{
		// Position
		Vector3 pos = _localTransform.localPosition;
		writer.Write(pos.x);
		writer.Write(pos.y);

		// Rotation
		writer.Write(_localTransform.eulerAngles.z);
	}
}
```

In order to sync this, we need to call its `commit()` method. we can either call it from a fixed update in this scrip or we can call it from a controller.<br>
We will be doing the latter.

```cs
public class PlayerController : MonoBehaviour
{
	public Synchronizable transformSync;
	public GameObject input;
	public bool IsLocalPlayer;
	public ushort PlayerId;

	private void FixedUpdate()
	{
		transformSync.Commit();
	}

	private void Start()
	{
		if (!IsLocalPlayer)
		{
			Destroy(input);
		}
	}
}
```

In order to move our players we can use whatever input system we want, in order to keep it simple, we are using the old input system.

```cs
public class PlayerMovement : MonoBehaviour
{
	public float speed = 10.0f;
	public float rotationSpeed = 180.0f;

	//store the transform of the object in a local variable inorder to save performance.
	private Transform _targetTransform;

	//get the target transform when script is instantiated.
	private void Awake() => _targetTransform = transform.parent;

	void Update()
	{
		// Get the horizontal and vertical axis.
		// By default they are mapped to the arrow keys.
		// The value is in the range -1 to 1
		float translation = Input.GetAxis("Vertical") * speed;
		float rotation = -Input.GetAxis("Horizontal") * rotationSpeed;

		// Make it move 10 meters per second instead of 10 meters per frame...
		translation *= Time.deltaTime;
		rotation *= Time.deltaTime;

		_targetTransform.Translate(0, translation, 0, Space.Self);

		_targetTransform.Rotate(0, 0, rotation);
	}
}
```

To spawn objects, all the Synchronizables must be synced.<br>
All players will spawn themselves and then tell the other clients that they have been spawned.

```cs
public class PlayerSpawnerSynchronizable : Synchronizable
{
	public static List<PlayerController> SpawnedPlayers = new List<PlayerController>();

	public Trinity Trinity;
	public GameObject PlayerPrefab;

	private void Awake() => SpawnedPlayers.Clear();

	public override void AssembleData(Writer writer)
	{
		if (SpawnedPlayers.Count > 0)
		{
			// Object/s was spawned
			writer.Write(true);

			//get last spawned Player
			PlayerController spawnedPlayer = SpawnedPlayers[SpawnedPlayers.Count - 1];

			writer.Write(spawnedPlayer.PlayerId);

			// Position
			Transform objTransform = spawnedPlayer.transform;
			Vector3 position = objTransform.position;
			writer.Write(position.x);
			writer.Write(position.y);

			// Rotation
			Quaternion rotation = objTransform.rotation;
			writer.Write(rotation.eulerAngles.z);

			// synchronizables
			var synchronizables = spawnedPlayer.GetComponentsInChildren<Synchronizable>();
			foreach (Synchronizable sync in synchronizables)
				writer.Write(sync.GetUID().ToString());
		}
		else
			// No objects were spawned
			writer.Write(false);
	}

	public override void DisassembleData(Reader reader)
	{
		// Was an object spawned?
		if (!reader.ReadBool())
			return;
		
		var newPlayer = Instantiate(PlayerPrefab, transform).GetComponent<PlayerController>();
		newPlayer.PlayerId = reader.ReadUshort();

		// Position
		newPlayer.transform.position =
			new Vector3(
				reader.ReadFloat(),
				reader.ReadFloat(),
				0
			);

		// Rotation
		newPlayer.transform.rotation =
			Quaternion.Euler(
				0,
				0,
				reader.ReadFloat()
			);

		// synchronizables
		var synchronizables = newPlayer.GetComponentsInChildren<Synchronizable>();
		foreach (Synchronizable sync in synchronizables)
			sync.OverrideUID(new Guid(reader.ReadString()), false);

		SpawnedPlayers.Add(newPlayer);
	}

	public void Spawn()
	{
		// Spawn new player
		var newPlayer = Instantiate(PlayerPrefab, transform).GetComponent<PlayerController>();
		newPlayer.IsLocalPlayer = true;
		newPlayer.PlayerId = Trinity.PlayerInfo.Index;
		SpawnedPlayers.Add(newPlayer);

		// Sync all children synchronizables
		var synchronizables = newPlayer.GetComponentsInChildren<Synchronizable>();
		int len = synchronizables.Length;
		for (int i = 0; i < len; i++)
			synchronizables[i].OverrideUID(Guid.NewGuid(), false);

		Commit();
	}
}
```

Now back to Unity, We need to create a player prefab and a spawner object.
1. Create an empty, name it "Spawner".
2. Add the PlayerSpawnerSynchronizable script to the spawner and assign Trinity to the Trinity field.
3. assign the Spawn() method of PlayerSpawnerSynchronizable to Matchmaking Menu's `GameStarted()` event.


For the player prefab, follow these steps.
1. Create a `2D Object / Sprites / Square`, and name it "Player".
2. Add the `PlayerController` and `Transform2DSynchronization` components.
3. Create a new empty as a child to Player, name it "Input".
4. In Input, add the `PlayerMovement` component.
5. In PlayerController, assign Transform2DSynchronization to the `Transform Sync` field and Input to the `Input` field.
6. Drag and drop the Player object to assets in order to make it a prefab, then delete the Player object from the scene.
7. In the Spawner object, add the Player prefab to `PlayerPrefab` field of PlayerSpawnerSynchronizable.

Playing and starting a match should resolve in something like this:

![](https://i.imgur.com/Y7nAriE.png)

It would be nice which one you control, so let's change the color of the player that you control.<br>
We can modify the PlayerController to accomplish this.

```cs
public class PlayerController : MonoBehaviour
{
	public Synchronizable transformSync;
	public GameObject input;
	public bool IsLocalPlayer;
	public ushort PlayerId;

	private void FixedUpdate()
	{
		transformSync.Commit();
	}

	private void Start()
	{
		if (!IsLocalPlayer)
		{
			Destroy(input);
		}
		else
		{
			GetComponent<SpriteRenderer>().color = Color.green;
		}
	}
}
```

![](https://i.imgur.com/2SqpqFq.png)