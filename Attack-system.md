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

## Universal part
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