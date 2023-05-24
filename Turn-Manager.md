# Turn Manager

The `TurnManager` is a script that is used to separate the player and enemy actions in different turns. This is done by first telling the player that their turn has ended. Then through an `EndMovement()` function, we make it impossible for the remaining player ships to move. Then we loop through the children of the `enemyFleet` and call the `Enemy` script function `StateCheck()` which allows the enemy to figure out which action they need to take. Then we finish up by calling `EndMovement()` again to make it possible again for the player to move.

```cs
private IEnumerator EndTurn()
{
    _currentTurn = enemyTurnNotification;
    StartCoroutine(TurnCoroutine(_currentTurn));
    beginEnemyTurn = true;
    EndMovement();
    yield return new WaitForSeconds(turnTimer);
    for (int i = 0; i < enemyFleet.transform.childCount; i++)
    {
        Transform enemyChild = enemyFleet.transform.GetChild(i);
        
        enemyChild.GetComponent<Enemy>().StateCheck();
    }
    
    _currentTurn = playerTurnNotification;
    yield return new WaitForSeconds(1.5f);
    StartCoroutine(TurnCoroutine(_currentTurn));
    endTurnButton.enabled = true;
    beginEnemyTurn = false;

    EndMovement();
    
    PlayersLeftInScene();
}
```