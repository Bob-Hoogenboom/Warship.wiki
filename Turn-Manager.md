# Turn Manager

The `TurnManager` is a script which is used to separate the player and enemy actions in different turns. This is done by first looping through the children of the `enemyFleet` and then calling the `enemy` script function `StateCheck()` which allows the enemy to do their turn. Then we loop through the children of the `playerFleet` and then we set the `ShipMoved` in `Ship.cs` to false so that the player can move their ships again.

```cs
public void EndTurn()
{
    // Activate the enemy turn
    Debug.Log("Enemy turn");
    
    for (int i = 0; i < enemyFleet.transform.childCount; i++)
    {
        enemyFleet.transform.GetChild(i).GetComponent<Enemy>().StateCheck();
    } 
    
    // Reset the player Actions
    Debug.Log("Player turn");
    
    for (int i = 0; i < playerFleet.transform.childCount; i++)
    {
        playerFleet.transform.GetChild(i).GetComponent<Ship>().shipMoved = false;
    }
}
```