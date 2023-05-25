# Player attack

When an enemy ship gets selected we run the `AttackEnemy()` function in `ShipManager.cs`. We call this from here to allow the `ShipManager.cs` to easily share the data of the `SelectedPlayerShip` which we can then use to calculate how much damage the enemy ship takes. Once we get to the `Player.cs` to run the `Attack(Transform targetShip)` funciton we make a sphere collider to see if an enemy is in range. Then we check through a foreach loop which is is the selected target from there on we run the `TakeDamage()` script in `Ship.cs`

The `Player.cs` has a function named Attack this function detects which detects when an enemyship is pressed wheter it is in range of the current selected player ship.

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