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
    private Slider _slider => GetComponent<Slider>();

    [Tooltip("This is the name of the exposed parameter")] 
    [SerializeField] private string volumeName;
    
    [SerializeField] private TextMeshProUGUI volumeLabel;

    private void Start()
    {
        ResetSliderValue();
        _slider.onValueChanged.AddListener(delegate
        {
            UpdateValueOnChange(_slider.value);
        });
    }
```
<br>

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/3c3331fe-d52d-4d84-b08c-dfa8bfbea3cf" width=75% height=auto> <br>

In-game we actually want to save the news changed values to the scriptable object, so with this small function we update the given values to the profile and keep it there until the player changes the values once again.
```cs
        private void UpdateValueOnChange(float value)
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

        if (!Mixer)
        {
            return volume;
        }
        
        foreach (Volume volumeControl in VolumeControl)
        {
            if (volumeControl.AudioName != name) continue;
            
            if (_saveInPlayerPref)
            {
                if (PlayerPrefs.HasKey(_prefPrefix + volumeControl.AudioName))
                {
                    volumeControl.AudioVolume = PlayerPrefs.GetFloat(_prefPrefix + volumeControl.AudioName);
                }
            }
            //resets the audio volume
            volumeControl.TempVolume = volumeControl.AudioVolume;

            //sets the mixer to match the volume
            if (Mixer)
            {
 
                Mixer.SetFloat(volumeControl.AudioName, Mathf.Log(volumeControl.AudioVolume) * 20f);

            }
            volume = volumeControl.AudioVolume;
            break;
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
        if (!Mixer) return;

        foreach (Volume volumeControl in VolumeControl)
        {
            if (_saveInPlayerPref)
            {
                if (PlayerPrefs.HasKey(_prefPrefix + volumeControl.AudioName))
                {
                    volumeControl.AudioVolume = PlayerPrefs.GetFloat(_prefPrefix + volumeControl.AudioName);
                }
            }
            
            //resets the audio volume
            volumeControl.TempVolume = volumeControl.AudioVolume;

            //sets the mixer to match the volume
            Mixer.SetFloat(volumeControl.AudioName, Mathf.Log(volumeControl.AudioVolume) * 20f);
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
        if (!Mixer) return;
        foreach (Volume volumeControl in VolumeControl)
        {
            if (volumeControl.AudioName != name) continue;
            
            if (volume == 0) volume = 0.1f;
            Mixer.SetFloat(volumeControl.AudioName, Mathf.Log(volume) * 20f);
            volumeControl.TempVolume = volume;
            break;
        }
    }

    /// <summary>
    /// Saves the updated values into the scriptable object.
    /// </summary>
    public void SaveAudioLevels()
    {
        if (!Mixer) return;

        foreach (Volume volumeControl in VolumeControl)
        {
            float volume = volumeControl.TempVolume;
            if (_saveInPlayerPref)
            {
                PlayerPrefs.SetFloat(_prefPrefix + volumeControl.AudioName, volume);
            }
            Mixer.SetFloat(volumeControl.AudioName, Mathf.Log(volume) * 20f);
            volumeControl.AudioVolume = volume;
        }
    }
```
<br>

## Ambient Sound

Within the game, ambient sound will be played from time to time.  This is done in the `AmbientSoundController`.  Within this controller you can assign all the ambient sounds you prefer in-game in a list.

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/afbc8393-8816-421f-a984-b0ec5062605f" width=65% height=auto>
<br>

Within the editor you will only need to assign the sound clips you ant, and the audiolistener (WHich is usually the Main Camera). Everything else is already preset, but if you want to change the timer itself with the `_audioInterval` which is now set to 25.

### Code

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class AmbientSoundsManager : MonoBehaviour
{
    [SerializeField] private AudioClip[] audioClips;
    [SerializeField] private AudioListener audioListener;
    private float _audioInterval = 25;
    private AudioSource _audioSource;
    // Start is called before the first frame update
    private void Awake()
    {
        _audioSource = gameObject.GetComponent<AudioSource>();
    }
 
    // Update is called once per frame
    private void Update()
    {
        _audioInterval -= Time.deltaTime;
        
            if (_audioInterval > 0) return;
        _audioSource.clip = audioClips[Random.Range(0, audioClips.Length)];
        _audioSource.Play();
        _audioInterval = 25;
    }
}
```

## Flow Charts

### Audio Manager
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/9c97b322-eda6-4ff8-81f2-688259f2f838" width=65% height=auto>

<br>

### Audio Mixer
<img src="https://github.com/Bob-Hoogenboom/Warship/assets/54799111/e2132a5d-e775-4699-ae67-35c6211451b8" width=45% height=auto>

