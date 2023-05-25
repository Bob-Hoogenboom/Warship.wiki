# Attack system
## Player attack

When an enemy ship gets selected we run the `AttackEnemy()` function in `ShipManager.cs`. We call this from here to allow the `ShipManager.cs` to easily share the data of the `SelectedPlayerShip` which we can then use to calculate how much damage the enemy ship takes. Once we get to the `Player.cs` to run the `Attack(Transform targetShip)` funciton we make a sphere collider to see if an enemy is in range. Then we check through a foreach loop which is is the selected target from there on we run the `TakeDamage()` script in `Ship.cs`.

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

When it is the enemies turn per ship we run the `statecheck()` in the `Enemy.cs` function we make a sphere collider around the enemy ship to see if a player ship is in range if there is we run a foreach loop to see if that ship is still alive. If it is alive we set it to the Attack state and run `EnemyAction()` in the same script which later on runs `TakeDamage()` in the `Ship.cs`.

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

When either the enemy or the player deal damage the last code execute will be `TakeDamage()` in `Ship.cs`. this will remove the value from the healthbar and then check wheter the healthbar is less than 0. If it is we run code to make the ship sink, turn off the healthbar and tell the ship it is dead so the player cannot interact with it anymore and the enemies cannot fire on it anymore.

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