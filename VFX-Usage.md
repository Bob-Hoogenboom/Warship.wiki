# VFX Usage within Warship

Within our game we make use of VFX effect to give the game more life. These effects are usually played when an action takes place.
Currently we make use of a few VFX Effects:
* BoatTrail
* HitExplosion
* Smoke
<br>

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/259e4617-943f-4654-bee4-51b42289ee55" width=30% height=auto>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/6aaa97aa-2865-4a57-a50f-88cc04004d32" width=30% height=auto>




All of these VFX effects are visible within the game. The `BoatTrail` is visible when a player moved a boat, or when the enemy boat moves from their position. `HitExplosion` is used when you or the enemy attacks one another. When you damage the other boat, this effect will play. And lastly, Smoke is used when a ship is destroyed.
<br>

All of these effects are called within Unity events, these Unity events are found in the `Player.cs`, `Enemy.cs` and the `Ship.cs`. In these Unity Events you will have to assign the chosen VFX effect (or Sound effect) and then give them the `Play()` function. 


```cs
    [SerializeField] private UnityEvent onAttack;

    private void Attack()
    {
       onAttack.Invoke();
       ///attack script
    }
``` 
## In the editor

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/d69e802b-13d9-44a5-addd-e553a48dc04b" width=45% height=auto>





