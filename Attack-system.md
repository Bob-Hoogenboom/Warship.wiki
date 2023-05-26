# Attack system
## Player attack

When an enemy ship is selected, we run the `AttackEnemy()` function in `ShipManager.cs`. We call this function to allow `ShipManager.cs` to easily share the data of the `SelectedPlayerShip`, which we can then use to calculate how much damage the enemy ship takes. Once we reach `Player.cs` to execute the `Attack(Transform targetShip)` function, we create a sphere collider to check if an enemy is within range. Then, using a foreach loop, we determine the selected target and proceed to execute the `TakeDamage()` script in `Ship.cs`.

```cs
public void AttackEnemy()
{
    if (SelectedPlayerShip == null) return;
    SelectedPlayerShip.GetComponent<Player>().Attack(SelectedEnemyShip);
    ClearOldSelection();
    turnManager.EnemiesLeftInScene();
}
```

```cs
public void Attack(Transform targetShip)
{
    onPlayerAttack.Invoke();
    Collider[] targetColliders = Physics.OverlapSphere(transform.position, (radius * 0.866f), enemyShips);

    foreach (Collider targetCollider in targetColliders)
    {
        if (targetCollider.transform != targetShip) continue;
    
        targetShip.GetComponent<Ship>().TakeDamage(_shipScript.Damage);
        GetComponent<Ship>().shipTurn = true;
        
        return;
    }
}
```
## Enemy Attack

During the enemy's turn for each ship, we execute the `StateCheck()` function in `Enemy.cs`. We create a sphere collider around the enemy ship to check if a player ship is within range. If a player ship is detected, we use a foreach loop to verify if the ship is still alive. If it is, we set it to the attack state and execute `EnemyAction()` within the same script, which later triggers `TakeDamage()` in `Ship.cs`.

```cs
public void StateCheck()
{
    if (_shipScript.shipDead) return;
    
    //OverlapSphere returns an array of every Collider of collision layer 'PlayerShips'
    Collider[] targetColliders = Physics.OverlapSphere(transform.position, (Radius * 0.866f), PlayerShips);
    
    if (targetColliders.Length == 0)
    {
        _states = WaypointsScript == null ? States.Skip : States.Move;
        
        EnemyAction();
        return;
    }
    
    foreach (Collider targetCollider in targetColliders)
    {
        _targetShip = targetCollider.GetComponentInParent<Transform>(); //gets first in the Collider[] to attack it

        _states = States.Skip;
        
        if (_targetShip.gameObject.GetComponent<Ship>().shipDead) continue;
        
        _states = States.Attack;
        EnemyAction();
        return;
    }
}
```
## Universal part

When either the enemy or the player inflicts damage, the last code to execute will be `TakeDamage()` in `Ship.cs`. This function removes the value from the health bar and checks if the health bar is less than 0. If it is, we execute code to make the ship sink, turn off the health bar, and mark the ship as dead so that the player can no longer interact with it and enemies cannot fire upon it.

```cs
public void TakeDamage(int damageTaken)
{
    onDamageTaken.Invoke();
    healthBar.value -= damageTaken;
    
    if (healthBar.value > 0) return;
    
    GameObject destroyedShip = gameObject;
    
    Vector3 position = destroyedShip.transform.position;
    Quaternion rotation = destroyedShip.transform.rotation;
    
    position.y = (float)-0.2;
    rotation = Quaternion.Euler(-50, rotation.eulerAngles.y, rotation.eulerAngles.z);

    destroyedShip.transform.position = position;
    destroyedShip.transform.rotation = rotation;
    
    healthBar.gameObject.SetActive(false);
    destroyedShip.layer = 9;
    destroyedShip.GetComponent<Ship>().shipDead = true;
}
```

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/51416880/4d022d26-0a71-4962-a187-76148a7d8bce" width=24% height=auto>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/51416880/34b2a0c6-a969-419b-b0a5-7cfa10c48dcb" width=24% height=auto>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/51416880/fccc094d-bfe1-4797-8c55-179d4dc889d4" width=24% height=auto>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/259e4617-943f-4654-bee4-51b42289ee55" width=24% height=auto>