# User Interface

The first thing you will see within a game is the User Interface (UI). So we made a functional UI that works and looks appealing for the player. The UI consists of multiple elements, but mostly out of buttons and sliders. We will be handling every panel and important element on this wiki page.

The `Main Menu` currently consists out of 3 different buttons:
* Game modes
* Options
* Exit <br/>

## MenuManager

All 3 buttons in the `Main Menu` have functions that either lead to another panel/menu, or will have another function like quitting the game. All these functions are handled in one single script called `MenuManager`.<br/>
The first function called `HandlePanels` manages the panels. This script can only access the panels that are added to the `nextpanel[]` list in the editor.
```cs
    [SerializeField] private GameObject[] nextPanel;
    [SerializeField] private GameObject currentPanel;

    public void HandlePanels(int i)
    {
        nextPanel[i].SetActive(true);
        currentPanel.SetActive(false);
        if (currentPanel == null) return;
            currentPanel = nextPanel[i];
    }
``` 
<br/>

The second function, `LoadScene`, has one simple function which is to load the desired Scene/Level for the players. This function makes use of the `SceneManagement` class which gives a developer the ability access Unity scenes through code.
```cs
    public void LoadScene(string loadNextScene)
    {
        SceneManager.LoadScene(loadNextScene);
    }
```
<br/>

The third and last function is also a simple function called `QuitGame`. This function can be added to a button in order to give the player the option to quit the game entirely.
```cs
    public void QuitGame()
    {
        Application.Quit();
    }
```
<br/>

## Resolution Controller

Within the `Resolution Controller` script we give the player the option to change their resolution within the game itself. This controller is handled in a dropdown menu within unity. This dropdown menu gives the player all the current available resolution options on their device. These resolutions are then added to a list and shown to the player.

<img src="https://user-images.githubusercontent.com/54799111/229485498-f3d241dd-e4c8-4bd1-9921-906763dc10b9.png" width=45% height=auto>

<br/>

In order to give the player this option, we wrote a script that gets the resolution and refreshrate of the players device. From there the player can choose an option to their liking. Most of this script is handled in the `Start` function provided by Unity itself. Within this function the code makes sure that every current available resolution and refreshrate option is added to the list and shown to the player.
```cs
[SerializeField] private TMP_Dropdown resolutionDropdown;

    private Resolution[] _resolutions;
    private List<Resolution> _filteredResolution;

    private float _currentRefreshRate;
    private int _currentResolutionIndex = 0;

    private void Start()
    {
        _resolutions = Screen.resolutions;
        _filteredResolution = new List<Resolution>();
        
        resolutionDropdown.ClearOptions();
        _currentRefreshRate = Screen.currentResolution.refreshRate;

        for (int i = 0; i < _resolutions.Length; i++)
        {
            if (_resolutions[i].refreshRate != _currentRefreshRate) continue;
                _filteredResolution.Add(_resolutions[i]);
        }

        List<string> options = new List<string>();
        for (int i = 0; i < _filteredResolution.Count; i++)
        {
            string resolutionOption = _filteredResolution[i].width + "x" + _filteredResolution[i].height + " " + _filteredResolution[i].refreshRate + " Hz";
            options.Add(resolutionOption);
            if (_filteredResolution[i].width != Screen.width && _filteredResolution[i].height != Screen.height) continue;
                _currentResolutionIndex = i;
        }
        
        resolutionDropdown.AddOptions(options);
        resolutionDropdown.value = _currentResolutionIndex;
        resolutionDropdown.RefreshShownValue();
        
    }
```
<br/>

To actually apply this new chosen resolution, we also made a small function called `SetResolution` which sets the current resolution to the chosen option from the available list.
```cs
    public void SetResolution(int resolutionIndex)
    {
        Resolution resolution = _filteredResolution[resolutionIndex];
        Screen.SetResolution(resolution.width, resolution.height, true);
    }
```
<br/>

## Screen Size Controller

By creating the script `ScreenSizeController` we give the player the option to play the game in different screen sizes. The player currently gets three options in-game: 
* FullScreen
* Windowed
* FullScreen Window 

All three of these options are all handled by the `ScreenSizeController` script and then used in the MenuManager object in the editor.
In order to keep the code simple for these three options, we made use of a switch case. Before we call the switch case, we made sure that the game always start on full screen to give the player the best gaming experience.
```cs
    [SerializeField] private TMP_Dropdown Dropdown;
    private int _screenMode;

    private void Awake()
    {
        Dropdown.value = 0;
    }

    public void setScreenSize()
    {
        _screenMode = Dropdown.value;
        switch (_screenMode)
        {
            case 0:
                Dropdown.value = 0;
                Screen.fullScreenMode = FullScreenMode.ExclusiveFullScreen;
                break;
            case 1:
                Dropdown.value = 1;
                Screen.fullScreenMode = FullScreenMode.Windowed;
                break;
            case 2:
                Dropdown.value = 2;
                Screen.fullScreenMode = FullScreenMode.FullScreenWindow;
                break;
        }
    }
```
## Audio 

Ofcourse within this game we also make use of different kind of audios.<br/>
Currently we make use of 4 different audio outputs:
* Master
* System
* Sound effect
* BGM

All of these audio outputs can be changed differently from each other in the option menu.<br/>
In order to do this we used multiple scripts and assets. The first and most imporant will be the Mixer, this is an asset that is standardly built into Unity itself.


### Audio Manager

```cs
using System.Collections.Generic;
using UnityEngine;

/// <summary>
/// Manages data getters and setters for the audio settings.
/// </summary>
public class AudioManager : MonoBehaviour
{
    [SerializeField] private Profiles profiles;

    [SerializeField] private List<AudioSliders> audioSliders = new List<AudioSliders>();

    private void Awake()
    {
        if (profiles == null) return;
            profiles.SetProfile(profiles);
    }

    private void Start()
    {
        if (Settings.profile && Settings.profile.audioMixer == null) return;
            Settings.profile.GetAudioLevels();
    }

    public void ApplyAudioChanges()
    {
        if (Settings.profile && Settings.profile.audioMixer == null) return;
            Settings.profile.SaveAudioLevels();
    }
}
```

### Audio Slider

In order to actually change the volumes within the game we had to create a few sliders in Unity. These sliders had to send their value to the Unity mixer to change the actual volume itself.

```cs
using TMPro;
using UnityEngine;
using UnityEngine.UI;

[RequireComponent(typeof(Slider))]
public class AudioSliders : MonoBehaviour
{
    private Slider slider
    {
        get { return GetComponent<Slider>(); }
    }

    [Tooltip("This is the name of the exposed parameter")] 
    [SerializeField] private string volumeName;
    
    [SerializeField] private TextMeshProUGUI volumeLabel;

    private void Start()
    {
        ResetSliderValue();
        slider.onValueChanged.AddListener(delegate
        {
            UpdateValueOnChange(slider.value);
        });
    }
```

In-game we actually want to save the news changed values to the scriptable object, so with this small function we update the given values to the profile and keep it there until the player changes the values once again.
```cs
    public void UpdateValueOnChange(float value)
    {
        if (volumeLabel == null) return;
            volumeLabel.text = Mathf.Round(value * 100.0f) + "%";

        if (!Settings.profile) return;
            Settings.profile.SetAudioLevels(volumeName, value);
    }
```

While this setting is not currently used, this feature will be added in the future. This function can be user for the player so that the changed volume can be reset back to the original values before it was changed.
```cs
    public void ResetSliderValue()
    {
        if (!Settings.profile) return;
            float volume = Settings.profile.GetAudioLevels(volumeName);
            UpdateValueOnChange(volume);
            slider.value = volume;
    }
} 
```

### Audio Profiles

In order to save the settings preferred by the Player, we make use of scriptable objects called `Audio Profiles`. These profiles save these changed settings across all the scenes as long as the player saves these changes. <br>
In order to save a newly chosen volume leven, We use two different floats; we use the float called `AudioVolume` as the current volume level of the game, and we use a second float for called the `TempVolume` which is the value to which the player chooses to change the volume level.

```cs
using UnityEngine;
using UnityEngine.Audio;

[System.Serializable]

public class Volume
{
    public string AudioName;
    public float AudioVolume = 1f;
    public float TempVolume = 1f;
}

public class Settings
{
    public static Profiles profile;
}
```

The scriptable objects called `Audio Profiles` can be made in Unity itself in the Asset menu. Assets >> Create >> Data >> Create Profile. <br>
These `Audio Profiles` directly change the Audio Mixer within Unity. The changes that the player made in the `Audio Profile` will be sent from this object to the `Audio Mixer` for each different audio that we choose to create. 


```cs
/// <summary>
/// Create a scriptable object to store the adjusted audio data in-game.
/// </summary>
[CreateAssetMenu(menuName = "Data/Create Profile")]
public class Profiles : ScriptableObject
{
    [SerializeField] public AudioMixer audioMixer;
    [SerializeField] private Volume[] volumeControl;

    public bool SaveInPlayerPref = true;
    public string PrefPrefix = "Settings_";
    
    public void SetProfile(Profiles profile)
    {
        Settings.profile = profile;
    }
    
```

This function makes sure every audio level is changed indiviually from the other, this also makes the audio system expandable in the future. We as developers only have to add a new group within the Audio mixer, and from there we assign this griup to the audio files that you wish to have within this group. When you change the audio, this audio file will have its value changed according to this group.<br>

<img src="https://user-images.githubusercontent.com/54799111/232784587-6b952b73-bfde-4513-9c60-2d1fa9fe9362.png" width=45% height=auto>


```cs
    /// <summary>
    /// Changes the Audio level by name.
    /// </summary>
    /// <param name="name"></param>
    /// <returns></returns>
    public float GetAudioLevels(string name)
    {
        float volume = 1f;

        if (!audioMixer)
        {
            return volume;
        }
        
        for (int i = 0; i < volumeControl.Length; i++)
        {
            if (volumeControl[i].AudioName == name)
            {
                if (SaveInPlayerPref)
                {
                    if (PlayerPrefs.HasKey(PrefPrefix + volumeControl[i].AudioName))
                    {
                        volumeControl[i].AudioVolume = PlayerPrefs.GetFloat(PrefPrefix + volumeControl[i].AudioName);
                    }
                }
                //resets the audio volume
                volumeControl[i].TempVolume = volumeControl[i].AudioVolume;

                //sets the mixer to match the volume
                if (audioMixer)
                {
                    audioMixer.SetFloat(volumeControl[i].AudioName, Mathf.Log(volumeControl[i].AudioVolume) * 20f);
                }
                volume = volumeControl[i].AudioVolume;
                break;
            }
        }
        return volume;
    }
```

This small function makes sure that the player changed values are actually applied in game. This is remembered even when you close the game, the profile will still exist in the game.

```cs
    /// <summary>
    /// Changes all the audio levels.
    /// </summary>
    public void GetAudioLevels()
    {
        if (audioMixer)
        {
            for (int i = 0; i < volumeControl.Length; i++)
            {
                if (SaveInPlayerPref)
                {
                    if (PlayerPrefs.HasKey(PrefPrefix + volumeControl[i].AudioName))
                    {
                        volumeControl[i].AudioVolume = PlayerPrefs.GetFloat(PrefPrefix + volumeControl[i].AudioName);
                    }
                }
                //resets the audio volume
                volumeControl[i].TempVolume = volumeControl[i].AudioVolume;

                //sets the mixer to match the volume
                audioMixer.SetFloat(volumeControl[i].AudioName, Mathf.Log(volumeControl[i].AudioVolume) * 20f);
            }
        }
    }
```

These small functions saves the updated values into the scriptable object, this overwrites the old values when it is saved by the player. THese new updated values are only saved when the player clicks on the button that has the `SaveAudioLevels()` function attached to it in a `OnCliCk()` event.

```cs
    /// <summary>
    /// Sets the audio level of the current scene with 'tempVolume' and changes it for the other scenes with 'volume'.
    /// </summary>
    /// <param name="name"></param>
    /// <param name="volume"></param>
    public void SetAudioLevels(string name, float volume)
    {
        if (audioMixer)
        {
            for (int i = 0; i < volumeControl.Length; i++)
            {
                if (volumeControl[i].AudioName == name)
                {
                    audioMixer.SetFloat(volumeControl[i].AudioName, Mathf.Log(volume) * 20f);
                    volumeControl[i].TempVolume = volume;
                    break;
                }
            }
        }
    }
```



```cs
    /// <summary>
    /// Saves the updated values into the scriptable object.
    /// </summary>
    public void SaveAudioLevels()
    {
        if (audioMixer)
        {
            float volume = 0f;
            for (int i = 0; i < volumeControl.Length; i++)
            {
                volume = volumeControl[i].TempVolume;
                if (SaveInPlayerPref)
                {
                    PlayerPrefs.SetFloat(PrefPrefix + volumeControl[i].AudioName, volume);
                }
                audioMixer.SetFloat(volumeControl[i].AudioName, Mathf.Log(volume) * 20f);
                volumeControl[i].AudioVolume = volume;
            }
        }
    }
}
```