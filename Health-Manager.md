# Health Manager

The Health Manager is a script we invoke every time a ship takes damage. We also check who is receiving the damage.

```cs
_hit = hit.transform;
if (_hit.IsChildOf(enemyFleet.transform))
{
	_enemyStats = _hit.GetComponent<Stats>();
	ChangeHealth(_playerStats.Damage, _enemyStats.HealthBar);
	return;
}

_playerStats = _hit.GetComponent<Stats>();
ChangeHealth(_enemyStats.Damage, _playerStats.HealthBar);
```

## Change Health

This will change the health value of the ship that takes damage damage. It will also check if the target is equal to or below zero health and if it is it will turn off that ship.

```cs
healthBar.value -= damageTaken;

if (healthBar.value > 0) return; 
_hit.gameObject.SetActive(false);
```