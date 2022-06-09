In this part, we are going to make a simple example in order to understand spawning of players, controller their position and synchronize their transforms. 
All source code is available.

## Setup
Information such as links and license agreements is available on the Alteruna discord server.

Create a new 2D project in Unity (Unity 2020.3 or later) and follow the guides [Get Alteruna Multiplayer](https://github.com/Alteruna/au-multiplayer-docs/wiki/00-Get-Alteruna-Multiplayer) and [Activate Your License](https://github.com/Alteruna/au-multiplayer-docs/wiki/01---Activate-Your-License).

### Setup the Multiplayer Component
- Create an empty GameObject in the scene.

![image](https://user-images.githubusercontent.com/90312525/172847475-daf52837-d22b-4bde-8451-d379ef354d47.png)

- Add the ``Multiplayer Component`` to the object.

<img src="https://user-images.githubusercontent.com/90312525/172847506-2e353399-6a1c-41a3-b80e-daf130b96891.png" width="300"/>
<img src="https://user-images.githubusercontent.com/90312525/172847744-13d3d1e6-a186-45bf-b58a-675a4eb75050.png" width="300"/>



### Create Player Avatar
#### Add cube mesh 
#### Add avatar component
#### Add transform synchronizables
#### Create AvatarController script

```cs
public class AvatarController : MonoBehaviour
{
	public float Speed = 10.0f;
	public float RotationSpeed = 180.0f;
        
        private Alteruna.Avatar _avatar;
        private SpriteRenderer _renderer;

        void Start()
	{
                // Get avatar component
                _avatar = GetComponent<Alteruna.Avatar>();
                _renderer = GetComponent<SpriteRenderer>();
        }

	void Update()
	{
                // Only let input affect avatar if belongs to me
                if (_avatar.IsMe)
                {
                        // In this example, we set the color every frame for clarity
                        _renderer.color = Color.green;

    		        // Get the horizontal and vertical axis.
		        float _translation = Input.GetAxis("Vertical") * Speed;
		        float _rotation = -Input.GetAxis("Horizontal") * RotationSpeed;

		        _translation *= Time.deltaTime;
		        _rotation *= Time.deltaTime;

		        transform.Translate(0, _translation, 0, Space.Self);
		        transform.Rotate(0, 0, _rotation);
                }
	}
}
```

Handles Input (only affect avatar in isMe) and decorate cube (green if isMe)
#### Save as prefab
### Attach to spawn/avatar list in Multiplayer component