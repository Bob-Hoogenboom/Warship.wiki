# stats

In the stats we set values for the ships to work with so we can change them in the editor.

```cs
[Header("Stats of the Ship")]
[SerializeField] private int maxHealth;
[SerializeField] private int damage;
[SerializeField] private Slider healthBar;

// This allows us to use the stats cross script
public int Damage => damage;
public Slider HealthBar => healthBar;

// Sets the healthBar value to the maxHealth
private void Awake()
{
    healthBar.maxValue = maxHealth;
    healthBar.value = maxHealth;
}
```