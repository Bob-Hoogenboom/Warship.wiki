# Player Movement

When the player selects a player ship we run the `HandleShipSelected()` function to activate the ship movement preperation code.

```cs
public void HandleShipSelected(GameObject ship)
{
    if (!PlayersTurn) return;

    if (ship.layer == 7)
    {
        SelectedEnemyShip = ship.transform;
        return;
    }
    
    Ship shipReference = ship.GetComponent<Ship>();

    if (CheckIfTheSameShipIsSelected(shipReference)) return;
    
    PrepareShipForMovement(shipReference);
}
```