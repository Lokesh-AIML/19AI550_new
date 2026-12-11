# Ex.No: 10 - Development of a 2D Coin Collector Game Using Unity
### DATE: 11.12.2026                                                                           
### REGISTER NUMBER : 212224240080 
### AIM: 
To develop a simple 2D Coin Collector game using Unity Game Engine and C# scripting, in which the player moves using keyboard controls and collects coins placed throughout the game environment.
### Algorithm:
```
1. Start the Unity application and create a new 2D project.
2. Create a Player GameObject using a 2D square sprite.
3. Add Rigidbody2D and Box Collider 2D components to the Player.
4. Create a C# script named PlayerMovement.
5. Write a program to control player movement using keyboard input (WASD or arrow keys).
6. Attach the movement script to the Player GameObject.
7. Create a Coin GameObject using a 2D circle sprite.
8. Add Circle Collider 2D to the Coin and enable the Is Trigger option.
9. Create and assign the appropriate tags to the Player and Coin.
10. Attach a C# script named CoinCollect to the Coin.
11. Duplicate the Coin GameObject and place multiple coins in the game scene.
12. Run the game and test player movement and coin collection.
```  
### Program:
### PlayerMovement.cs
```
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    public float speed = 5f;

    private Rigidbody2D rb;
    private Vector2 movement;

    void Start()
    {
        rb = GetComponent<Rigidbody2D>();
    }

    void Update()
    {
        movement.x = Input.GetAxisRaw("Horizontal");
        movement.y = Input.GetAxisRaw("Vertical");

        movement = movement.normalized;
    }

    void FixedUpdate()
    {
        rb.MovePosition(
            rb.position + movement * speed * Time.fixedDeltaTime
        );
    }
}
```
### CoinCollect.cs
```
using UnityEngine;

public class CoinCollect : MonoBehaviour
{
    void OnTriggerEnter2D(Collider2D other)
    {
        if (other.CompareTag("Player"))
        {
            Destroy(gameObject);
            Debug.Log("Coin Collected!");
        }
    }
}
```
### Output:
<img width="1918" height="1132" alt="image" src="https://github.com/user-attachments/assets/0e16eb54-9e7c-4468-8aef-71e71fccfe2f" />

<img width="1918" height="1129" alt="image" src="https://github.com/user-attachments/assets/02dc529b-28a0-47fe-b5c9-00a359d2f76d" />

### Result:
Thus, a simple 2D Coin Collector game was successfully developed using Unity and C# scripting. The player was able to move using keyboard controls, interact with coins, and collect them. The collected coins disappeared from the game scene, and a confirmation message was displayed in the Unity Console.
