# Player Movement
## Player Selection

When the player selects a player ship we run the `HandleShipSelected()` in the `ShipManager.cs` function to activate the ship movement preparation code called `PrepareShipForMovement()` in the same code. We then activate the glow to allow the playet to know which ship has been selected then through the `ShowRange()` function in `Movement.cs`.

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

```cs
private void PrepareShipForMovement(Ship shipReference)
{
    if (shipReference.shipTurn) return; 
    
    if (SelectedPlayerShip != null) ClearOldSelection();

    SelectedPlayerShip = shipReference;
    SelectedPlayerShip.Select();
    movementScript.ShowRange(SelectedPlayerShip, hexGridScript);
}
```

```cs
public void ShowRange(Ship selectedShip, HexGrid hexGrid)
{
    Vector3 shipPosition = selectedShip.transform.position;
    _movementRange = GraphSearch.BFSGetRange(hexGrid, hexGrid.GetClosestHex(shipPosition), selectedShip.MovementPoints);

    Vector2Int shipPos = hexGrid.GetClosestHex(shipPosition);
    
    foreach (Vector2Int hexPosition in _movementRange.GetRangePositions())
    {
        if (shipPos == hexPosition) continue;
        hexGrid.GetTileAt(hexPosition).EnableHighlight();
    }
}
```

## Player 