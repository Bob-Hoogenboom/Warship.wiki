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

## Player Movement
When the ship has been selected and the area is shown where the player can move the player can select a tile. If the player selects a tile we run the `HandleTerrainSelected()` in `ShipManager.cs` Where we check if that tile is in range if it isn't we unselect the player if it is selected we run the `HandleTargetHexSelected()`. First we run the if statement so that we can show off which route the ship takes which allso allows the player to confirm after ward if they want to go here because once the tile gets selected again we run the `MoveShip()` in the `Movement.cs`. which smootly moves to ship to the center of each tile until it reaches the final tile.

```cs
public void HandleTerrainSelected(GameObject hexGameObject)
{
    if (SelectedPlayerShip == null || !PlayersTurn) return;

    HexData selectedHex = hexGameObject.GetComponent<HexData>();

    if (HandelHexOutOfRange(selectedHex.Grid) || HandleSelectedHexIsShipHex(selectedHex.Grid)) return;

    HandleTargetHexSelected(selectedHex);
}
```

```cs
private void HandleTargetHexSelected(HexData selectedHex)
{
    if (_previouslySelectedHex == null || _previouslySelectedHex != selectedHex)
    {
        _previouslySelectedHex = selectedHex;
        movementScript.ShowPath(selectedHex.Grid, hexGridScript);
        return;
    }

    SelectedPlayerShip.shipTurn = true;
    movementScript.MoveShip(SelectedPlayerShip,hexGridScript); 
    PlayersTurn = false;
    SelectedPlayerShip.MovementFinished += ResetTurn;
    ClearOldSelection();

    for (int i = 0; i < playerFleet.childCount; i++)
    {
        if (playerFleet.GetChild(i).GetComponent<Ship>().shipTurn == false) return;
    }
    turnManager.InvokeEndTurn();
}
```

```cs
public void MoveShip(Ship selectedShip, HexGrid hexGrid)
{
    selectedShip.MoveTroughPath(_currentPath.Select(pos=> hexGrid.GetTileAt(pos).transform.position).ToList());
    MovementAudio.Play();
}
```