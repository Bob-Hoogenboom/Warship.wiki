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
<img src="https://user-images.githubusercontent.com/54799111/234281139-7fe41829-77c3-4dce-98bb-76e36d202964.png" width=45% height=auto>



## Code
```cs
public class AllyInformationHandler : MonoBehaviour
{
    [SerializeField] private Slider healthSlider;
    [SerializeField] private Image currentProfilePicture;
    [SerializeField] private Ship activeShip;
    
    private Slider _selectedShipSlider;
    private ShipManager _shipManager;
    
    public Sprite currentImage;

    void Awake()
    {
        _shipManager = FindObjectOfType<ShipManager>();
    }

    public void GetSelectedShip()
    {
        if (_shipManager.SelectedShip == null) return;
        
        activeShip = _shipManager.SelectedShip;
        healthSlider.maxValue = activeShip.GetComponent<Ship>().HealthBar.maxValue;
        healthSlider.value = activeShip.GetComponent<Ship>().HealthBar.value;
        HandleProfileImage();
    }

    private void HandleProfileImage()
    {
        currentImage = activeShip.GetComponent<Ship>().profileTag;
        currentProfilePicture.sprite = currentImage;
    }
}
```