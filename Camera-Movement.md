## 🔃Camera Panning

<img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/48d8901d-cefe-4cca-88fa-364d4e579a11" width=75% height=auto>
<br> The panning is done by saving the first mouse position when the player clicks and holds. When the player drags it updates the new location and calculates the distance between clicking and the new updated mouse position.

Every time it gets this new position it calculates the distance with the screen resolution and makes sure the panning speed is equally as fast for smaller screens as for bigger screens. 

```csharp    
private Vector2 ScaleScreenToWorldSize(float camAspect, float camFOV, float camScreenPixelWidth,
        float camScreenPixelHeight, float screenW, float screenH)
    {
        float cameraWidth = camAspect * camFOV * 2f;
        float cameraHeight = camFOV * 2f;
        float screenWorldWidth = screenW * (cameraWidth / camScreenPixelWidth);
        float screenWorldHeight = screenH * (cameraHeight / camScreenPixelHeight);
        
        return new Vector2(screenWorldWidth, screenWorldHeight);
    }
```
Then the camera's position is simply replaced by the new calculated position.


## 🔎Camera Zoom

<br><img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/971d6833-b826-4f82-a1d7-921b60bb4dfc" width=75% height=auto>
<br> when the player scrolls the mouse wheel. The scrollAxis value is read by the camera script and its just simply multiplied by the zooming speed. Then it changes the Field of View of the camera to be more zoomed in.

## 👓Camera Focus

<br><img src="https://github.com/Bob-Hoogenboom/Warship/assets/55579218/893ae871-93c8-41e9-94de-5e018871c071" width=75% height=auto>
<br> The focus is intresting because it is basicly a combination of the  'Camera Zoom' and the 'Camera Panning'.

It first shoots a raycast and extracts the hit position of the raycast in the world. It then calculates the distance of the raycast hit point and the selected ship and moves the camera that exact diustance so the selected ship is exactly in the middle of the camera frame.

Then it zooms in on the Selected ship by a set amount and stays zoomed in until the player moves the camera away from the selected ship.

```csharp    
private IEnumerator IsInFocus(Vector3 focusPosition)
    {
        while (Vector3.Distance(transform.position, focusPosition) <= 1f) 
        {
            cmVirtualCamera.m_Lens.FieldOfView = focusValue;
            yield return null;
        }
    
        cmVirtualCamera.m_Lens.FieldOfView = _currentFOVValue;
        _isFocussing = false;
    }
```

