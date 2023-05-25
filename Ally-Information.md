## Ally Information
In order to check the information of the selected allied ship, we built a script that activated a part of the UI which shows the exact information needed of every individual ship.<br>

Ofcourse these variables need to be assigned in the Unity editor aswell. 
The `EnemyManager` script needs to be assigned to an UI panel within the canvas of your game. Once assigned you will get see 4 empty variables.
* Health Slider
* Current Profile Picture
* Active Ship
* Current Image

<br>

Out of these 4 options you will need to fill 2 yourself; The `Health Slider` and the `Current Profile Picture`.
These two are not assigned by the script, and will not work if not assigned properly.
<br>

To find these you will need to add a health slider within the UI element which tracks the health of the selected ship, and a blank image with no sprite.

<img src="https://user-images.githubusercontent.com/54799111/234265303-04df9d3f-6980-4cee-8d6b-6153af0cc095.png" width=45% height=auto>

<br>

In order for the script to actually get the image and ship object, you need to assign the `GetSelectedShip()` in an event from another script, this script is called the `SelectionManager`, this script will be assigned to an empty gameobject.<br>
First you will need to activate the UI element which the `AllyInformationHandler` is assigned, from there you will access `GetSelectedShip()` in an `Unity Event`. 

<img src="https://user-images.githubusercontent.com/54799111/234279145-09880295-c657-405c-b88a-57b4a3ca5d48.png" width=45% height=auto>

<br>

After that all of the above instructions are completed, make sure every ship has the needed `Profile Tag` and `Healthbar Slider` assigned on their gameobject. This can all be done in the `Ship` script
* The profile tag is the profile picture of every ship, this way you can identify every ship.
* The healthbar slider is the value slider next to the profile picture which shows how much health the selected ship currently has.<br>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/ed7fe5a0-6bc2-4407-89cd-ff1d5da43afb" width=45% height=auto>



### Code
```cs
using UnityEngine;
using UnityEngine.UI;

public class AllyInformationHandler : MonoBehaviour
{
    [SerializeField] private Slider healthSlider;
    [SerializeField] private Image currentProfilePicture;

    private Slider _selectedShipSlider;
    private ShipManager _shipManager;

    private void Awake()
    {
        _shipManager = FindObjectOfType<ShipManager>();
    }

    public void GetSelectedShip()
    {
        if (_shipManager.SelectedPlayerShip == null) return;
        
        Ship activeShipScript = _shipManager.SelectedPlayerShip.GetComponent<Ship>();
        
        healthSlider.maxValue = activeShipScript.HealthBar.maxValue;
        healthSlider.value = activeShipScript.HealthBar.value;
        
        currentProfilePicture.sprite = activeShipScript.profileTag;
    }


}
```

## Enemy Information

When opening the Ally information panel, you will see three small elements in the right side of this panel. These three elements show which enemies are alive and which not.<br>

When the enemy has a blue border, they are stil active in battle. When the enemy has an orange border, they have been destroyed.<br>

**All active.**<br>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/cf3dc7c5-e9b7-4b05-bb93-ae144b8f0fa9" width=45% height=auto>
<br>

**Third enemy has been destroyed.**<br>
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/d38b8076-9d17-47ed-ae1a-99fadac3cf74" width=45% height=auto>
<br>

You will need to assign a few elements in the Unity editor in order to make this script work, firstly you will need to find the UI element in which the enemy information panel has been placed.<br>
InGamePanel -> PlayerInformation -> EnemiesInRange -> EnemiesInRange(1-3).<br>
When you have these `EnemiesInRange` you will assign the `EnemyInformation.cs` script. Within these script you will have three empty elements:
* Enemy Ship.
* Enemy Border.
* Dead Ship Border. <br>

The enemy ship will be the enemy ship object itself, in this element you need to place one of the enemy ship objects in the `EnemyFleet`.
In the enemy border you will need to assign the child object of the `EnemyInRange(1-3)` called `EnemyProfileImage`. Every EnemyInRange object has an `EnemyProfileImage` child object, and you will need to assign this everytime individually. 
Lastly, the dead ship border is one sprite which can be applied the same to every ship. This is called `T_EnemyFrameClicked`. This is the orange border that is visible when an enemy is destroyed.<br>

## Code

```csharp
using UnityEngine;
using UnityEngine.UI;

public class EnemyInformation : MonoBehaviour
{ 
    [SerializeField] private Ship _enemyShip;
    [SerializeField] private Image enemyBorder;
    [SerializeField] private Sprite deadShipBorder;
    private Image enemyPictures;

    private void Awake()
    {
        enemyPictures = GetComponent<Image>();
        enemyPictures.sprite = _enemyShip.GetComponent<Ship>().profileTag;
    }

    private void Update()
    {
        if (!_enemyShip.shipDead) return;
        enemyBorder.sprite = deadShipBorder;
    }
}
```

