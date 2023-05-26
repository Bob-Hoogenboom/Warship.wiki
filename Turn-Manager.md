# Turn Manager

The `TurnManager` is a script used to separate player and enemy actions into different turns. This is achieved by notifying the player that their turn has ended. By invoking the `EndMovement()` function, the remaining player ships are prevented from moving. Next, the script iterates through the children of the `enemyFleet` object and calls the `StateCheck()` function of the `Enemy` script, allowing the enemy to determine its next action. Finally, the `EndMovement()` function is called again to allow the player to move once more.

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

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/51416880/a8b605d9-420c-444c-babe-05b9b80cd336" width=45% height=auto>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/51416880/5f240889-de7d-4812-ac81-c82f2756c3bc" width=45% height=auto>
