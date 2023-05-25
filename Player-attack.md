# Player attack

The `Player.cs` has a function named Attack this function detects which detects when an enemyship is pressed wheter it is in range of the current selected player ship.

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