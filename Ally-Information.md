## Ally Information
In order to check the information of the selected allied ship, we built a script that activated a part of the UI which shows the exact information needed of every individual ship.<br>


```cs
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
```