# Health Manager

The Health Manager is a script we invoke every time a ship takes damage. We also check who is receiving the damage.

```cs
private void Update()
{
	if (!Input.GetMouseButtonDown(0)) return;

	Ray ray = _camera.ScreenPointToRay(Input.mousePosition);
	if (!Physics.Raycast(ray, out RaycastHit hit, Mathf.Infinity)) return;

	_hit = hit.transform;
	// Here we check if the target is an enemy ship and then change the health of one of the enemies ships if true
	if (_hit.IsChildOf(enemyFleet.transform))
	{
		_enemyStats = _hit.GetComponent<Stats>();
		ChangeHealth(_playerStats.Damage, _enemyStats.HealthBar);
		return;
	}

	// Here we change the health of one of the player's ships
	_playerStats = _hit.GetComponent<Stats>();
	ChangeHealth(_enemyStats.Damage, _playerStats.HealthBar);
}
```

## Change Health

This will change the health value of the ship that got hit. It will also check if the target is equal to or below zero health and if it is it will turn off that ship.

```cs
private void ChangeHealth(int damageTaken, Slider healthBar)
{
    healthBar.value -= damageTaken;
    
    if (healthBar.value > 0) return; 
    _hit.gameObject.SetActive(false);
}
```