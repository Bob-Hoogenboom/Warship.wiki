## Player Selection

When the player selects a player ship, we run the `HandleShipSelected()` function in the `ShipManager.cs` script to activate the ship movement preparation code called `PrepareShipForMovement()`. We then activate the glow to let the player know which ship has been selected, using the `ShowRange()` function in `Movement.cs`.

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/086f05dd-1ea7-41f2-9e06-77329bd40bf6" Width= 60%>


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
Once the ship has been selected and the area where the player can move is shown, the player can select a tile. If the player selects a tile, we run the `HandleTerrainSelected()` function in `ShipManager.cs`. We check if that tile is within range, and if it isn't, we unselect the player. If it is within range, we run the `HandleTargetHexSelected()` function. First, we use an if statement to show the route the ship will take, allowing the player to confirm if they want to go there. 

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/621d512d-13cd-4a1e-8727-1d129a12a132" Width= 60%>

Once the tile is selected again, we run the `MoveShip()` function in `Movement.cs`, which smoothly moves the ship to the center of each tile until it reaches the final tile.

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/10758638-5264-4091-927f-47ea4524e9f3" Width= 60%>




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