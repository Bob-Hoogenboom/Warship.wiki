## Audio 

Ofcourse within this game we also make use of different kind of audios.<br/>
Currently we make use of 4 different audio outputs:
* Master
* System
* Sound effect
* BGM

All of these audio outputs can be changed differently from each other in the option menu. If you want the values of these outputs to change, make sure to assign correct tag to each individual sound effect (mp3 file). Otherwise the Audio Editor is not effective.<br/>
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

<img src="https://user-images.githubusercontent.com/54799111/232784587-6b952b73-bfde-4513-9c60-2d1fa9fe9362.png" width=65% height=auto>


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
<br>
## Ambient Sound

Within the game, ambient sound will be played from time to time.  This is done in the `AmbientSoundController`

### Code
